# Conjunction Data Analysis in Digital Forensics

This lecture chapter synthesizes cross-source forensic analysis across endpoint, network, identity, and cloud/mobile artefacts — showing how to combine multiple conditions logically (**conjunction**) to narrow hypotheses while avoiding unsupported leaps.

## 1. Foundations: Conjunction vs Correlation vs Causation

A single artefact rarely settles an investigation:
- A USB insertion event proves a device was attached, **not** that a file was copied.
- A file-access timestamp does **not** identify the human operator.
- A network transfer size does **not** establish the transferred file's content.

| Concept | Definition | Forensic Boundary |
| :--- | :--- | :--- |
| **Conjunction** (`A ∧ B`) | Two or more stated conditions hold simultaneously. | Narrows candidate explanations, but does not prove how they relate. |
| **Correlation** | Observed statistical or temporal association between events. | Co-occurrence can be coincidental or driven by confounders. |
| **Causation** | A supported mechanism linking cause to effect. | **`A ∧ B` does not logically imply `A` caused `B`.** |

### Digital Evidence Ecosystem & Workflow
- **Sources:** Endpoint (NTFS, Event Logs, LNK, Prefetch, browser history), Network (DNS, proxy, firewall, VPN, NetFlow), Identity (logon, MFA, access audits), Cloud/Mobile (sync, messages, device records).
- **Workflow:** Scope & authority → Preserve & acquire (hashes, chain of custody) → Examine & normalize (retain raw fields alongside normalized values) → Analyze & corroborate (test competing hypotheses) → Report (source-to-conclusion traceability).

## 2. Boolean Logic, Set View, and Predicate Design

### Boolean & Set Operators
- **AND (`A ∩ B`):** Events satisfying both criteria (e.g., logon by account `A` AND access to file `F`).
- **OR (`A ∪ B`):** Events satisfying at least one criterion (e.g., USB copy OR cloud upload as possible egress routes).
- **NOT (`A \ B`):** Events in `A` excluding `B` (e.g., activity outside an approved maintenance window).
- **Parentheses matter:** `A AND (B OR C)` is different from `(A AND B) OR C`.

### Making Every Predicate Testable
Every condition in a conjunction rule should specify:
1. **Actor:** User SID or account ID within scope.
2. **Object:** SHA-256 hash or stable path identifying the target file.
3. **Action:** Specific event type supporting the claimed operation.
4. **Time:** Normalized timestamp within an explicit uncertainty window.
5. **Source:** Documented artefact with provenance.

```sql
-- Conceptual SQL-style conjunction (always retain non-matching rows for counter-hypothesis testing)
SELECT *
FROM identity_events i
JOIN file_events f ON i.host = f.host AND i.account = f.account
JOIN usb_events u  ON i.host = u.host
WHERE i.account = 'student01'
  AND f.target_hash = '<SHA-256>'
  AND f.utc_time BETWEEN u.connect_utc AND u.disconnect_utc;
```

> **Conjunction ≠ Independent Corroboration:** Two tools parsing the same Windows Event Log are **not** two independent sources. True independence spans separate vantage points (e.g., endpoint artefacts + remote proxy/server audit logs).

## 3. Data Preparation, Normalization, and Pitfalls

### Common Join Keys & Pitfalls
| Join Key | Pitfall to Watch For |
| :--- | :--- |
| **Account / SID** | Shared accounts, unattended sessions, and identity-mapping errors. |
| **File Hash** | Proves identical content, not necessarily the same file instance or copy event. |
| **Path / Filename** | Renames, duplicate filenames, and reused mount points/drive letters. |
| **IP Address** | NAT, DHCP lease churn, VPNs, and IP reassignment. |
| **Device Serial** | Virtual or auto-generated serial IDs can mislead attribution. |

### Time Normalization & Three-Valued Logic
- **Always normalize to UTC** while retaining the original raw timestamp and timezone; record precision, collection delay, and clock skew; justify tolerance windows (e.g., `±2 s`, `±5 s`, `±10 s`).
- **Three-Valued Logic for Missing Data:**
  - `TRUE`: Supported by a validated record.
  - `FALSE`: Contradicted by available records.
  - `UNKNOWN`: Logs unavailable, incomplete, or not collected — **never silently turn `UNKNOWN` into `FALSE`**.
- **Defensible Evidence Matrix:** One row per *observed event* (columns: `source ID | raw time | UTC time | actor | action | object | device | hash | parser | confidence | notes`), strictly separating observation, interpretation, and hypothesis.

## 4. Analytical Methods

1. **Rule-Based Filtering:** `AND` across explicit attributes.
2. **Temporal Joins:** Link events within a bounded time interval.
3. **Entity Resolution:** Match identifiers across disparate logs.
4. **Graph / Link Analysis:** Nodes (`person`, `account`, `host`, `device`, `file`, `IP`) and edges (`authenticated`, `accessed`, `connected`, `uploaded`) annotated with source, time, and uncertainty.
5. **Super-Timeline Reconstruction:** Merge filesystem, OS, app, and network events (e.g., `Plaso/log2timeline` + `Timesketch`), then investigate gaps, conflicts, and clock jumps.
6. **Hypothesis-Driven Testing:** Define competing hypotheses (`H1`, `H2`, `H3`) and actively seek **disconfirming** evidence as well as supporting evidence.

## 5. Worked Case Study — Project Atlas

**Scenario:** Between `10:00–10:10 MYT`, confidential file `Atlas_Design.pdf` may have left laptop `LAB-LT07` under account `student01`.

### Observed Synthetic Records
| Time (MYT) | Source | Observed Event |
| :--- | :--- | :--- |
| `09:58:40` | Identity | `student01` interactive logon on `LAB-LT07` |
| `10:01:55` | USB | Device serial `USB-7C2` connected to `LAB-LT07` |
| `10:02:14` | Endpoint | `Atlas_Design.pdf` opened on `LAB-LT07` |
| `10:03:10` | LNK | LNK reference to `Atlas_Design.pdf` on `LAB-LT07` |
| `10:04:02` | Proxy | `24 MB POST` to `files.example.test` |
| `10:04:04` | Proxy | HTTP `200` response under `student01` session (no payload capture) |
| `10:06:20` | USB | `USB-7C2` disconnected from `LAB-LT07` |

### Conjunction Evaluation & Claim Classification
Let:
- `A` = `student01` session on `LAB-LT07`
- `B` = `Atlas_Design.pdf` opened on `LAB-LT07`
- `C` = `USB-7C2` attached during `B`
- `D` = File content written to `USB-7C2`
- `E` = Uploaded POST payload matches `Atlas_Design.pdf` hash

Then **`A ∧ B ∧ C = TRUE`** (establishes opportunity and temporal co-occurrence), while **`D` and `E` are `UNKNOWN`**.

| Claim | Classification | Rationale |
| :--- | :---: | :--- |
| 1. `student01` logged into `LAB-LT07` before file access | **Supported** | Backed by identity log (subject to account-attribution caveats). |
| 2. `USB-7C2` was attached during file access | **Supported** | Within connect/disconnect window (subject to clock-skew checks). |
| 3. `Atlas_Design.pdf` was copied to `USB-7C2` | **Unknown** | No target-device write record or content hash match (`D` unproven). |
| 4. The `24 MB POST` contained `Atlas_Design.pdf` | **Unknown** | Proxy metadata lacks payload inspection or server-side hash (`E` unproven). |

### Evidence-to-Claim Ladder
1. **Observation:** USB arrival at `10:01:55`.
2. **Corroborated Event:** USB attached while `Atlas_Design.pdf` was accessed.
3. **Supported Inference:** Copying to USB was technically possible.
4. **Unsupported Leap (Avoid!):** *"student01 copied the file to USB."*
- **Next acquisitions needed:** USB filesystem metadata/image, cloud upload audit logs, and content hashes.

## 6. Toolchain, Errors, and Reporting

- **Toolchain:** Autopsy / The Sleuth Kit (filesystem), Plaso / `log2timeline` (super-timelines), Timesketch (collaborative review), SQLite / Python `pandas` (transparent joins & filters), Wireshark (packet inspection).
- **Error Trade-off:** Tighter rules reduce **false positives** (e.g., generic filename matches) but can increase **false negatives** (missing true activity when logs are incomplete or clocks are skewed).
- **Courtroom-Ready Reporting:** State acquisition methods, hashes, tool versions, exact predicates, and limitations; separate **factual observation** from **expert inference**; disclose alternative explanations and contradictory records so another examiner can reproduce the result.

## 7. Quick Knowledge Check (Key Answers)

- **Why does `A ∧ B` not imply `A` caused `B`?** Conjunction only shows both conditions held; it does not establish a causal mechanism or rule out confounders/coincidence.
- **Two pitfalls when joining on IP address:** NAT/shared egress IPs, DHCP dynamic reassignment, or VPN tunneling.
- **How to represent a missing log:** As `UNKNOWN` (three-valued logic), never silently as `FALSE`.
- **What proves a file's content reached a destination?** Content hash match (e.g., SHA-256) or payload/filesystem evidence on the destination device or server.
- **What makes two sources independent?** Different collection vantage points/mechanisms (e.g., endpoint OS artefact vs remote server/proxy log), not two parsers reading the same log file.

## References

- NIST SP 800-86: *Guide to Integrating Forensic Techniques into Incident Response*
- SWGDE 18-F-002-2.0: *Digital Evidence Collection*
- Casey et al. (2017): *CASE and Cyber-Investigation Interoperability*
- CASE Ontology Specification
