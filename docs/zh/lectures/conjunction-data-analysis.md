# 合取数据分析（Conjunction Data Analysis）

本讲义总结数字取证中的**跨源合取数据分析方法论**，串联终端、网络、身份认证与云/移动端多源证据，说明如何通过逻辑合取（Conjunction）收窄假设范围，同时避免缺乏实证的过度推断。

## 1. 基础概念：合取 vs 相关性 vs 因果性

单一证据（Single Artefact）通常无法独自定案：
- 一条 USB 插入事件只证明设备曾接入，**不能**证明发生过文件拷贝。
- 一条文件访问时间戳**不能**直接确定键盘前的真实操作人。
- 一条网络上传流量大小**不能**证明传输的具体文件内容。

| 概念 | 定义 | 取证边界 |
| :--- | :--- | :--- |
| **合取（Conjunction，`A ∧ B`）** | 两个或多个明确条件同时成立。 | 可收窄解释范围，但不直接证明二者存在因果关系。 |
| **相关性（Correlation）** | 变量或事件之间观察到的统计或时间关联。 | 可能是巧合或受混淆因素（confounder）影响。 |
| **因果性（Causation）** | 有机制支撑的因果链条。 | **`A ∧ B` 在逻辑上绝不意味着 `A` 导致了 `B`。** |

### 数字证据生态与标准流程
- **证据源**：终端（NTFS、系统事件日志、LNK、Prefetch、浏览器历史）、网络（DNS、代理、防火墙、VPN、NetFlow）、身份（登录、MFA、访问审计）、云与移动端（文件同步、短信、设备记录）。
- **标准流程**：明确范围与合法授权 → 固定与提取（哈希校验、保管链）→ 解析与归一化（**保留原始字段**与归一化字段）→ 关联与印证（检验竞争假设）→ 报告（确保“证据源 → 结论”全程可追溯）。

## 2. 布尔逻辑、集合视角与可检验谓词

### 布尔运算与集合解释
- **AND（`A ∩ B`）**：同时满足两个条件（如：账号 `A` 登录 **且** 访问文件 `F`）。
- **OR（`A ∪ B`）**：至少满足其一（如：USB 拷贝 **或** 云盘上传作为可能外泄路径）。
- **NOT（`A \ B`）**：属于 `A` 但不属于 `B`（如：发生在批准维护窗口**之外**的活动）。
- **括号优先级至关重要**：`A AND (B OR C)` 与 `(A AND B) OR C` 含义完全不同。

### 谓词设计（让每个条件都可检验）
1. **Actor（主体）**：范围明确的用户 SID 或账号 ID。
2. **Object（客体）**：目标文件的 SHA-256 哈希或稳定路径。
3. **Action（动作）**：能支撑所声称操作的具体事件类型。
4. **Time（时间）**：带明确误差窗口的归一化时间戳。
5. **Source（来源）**：有完整溯源记录的证据源。

```sql
-- 概念化 SQL 合取查询（务必保留未匹配行，用于反假设检验）
SELECT *
FROM identity_events i
JOIN file_events f ON i.host = f.host AND i.account = f.account
JOIN usb_events u  ON i.host = u.host
WHERE i.account = 'student01'
  AND f.target_hash = '<SHA-256>'
  AND f.utc_time BETWEEN u.connect_utc AND u.disconnect_utc;
```

> **合取 ≠ 独立印证（Independent Corroboration）**：用两个不同工具解析**同一份** Windows 事件日志，不算两个独立证据源；真正的独立印证应来自不同观测点（例如终端本地痕迹 + 远端代理/服务器审计日志）。

## 3. 数据准备、时间归一化与常见陷阱

### 常见关联键（Join Keys）及陷阱
| 关联键 | 常见陷阱 |
| :--- | :--- |
| **账号 / SID** | 共享账号、未锁屏会话、身份映射错误。 |
| **文件哈希** | 只证明内容相同，不代表是同一个文件实例或发生过拷贝。 |
| **路径 / 文件名** | 重命名、同名文件、复用盘符或挂载点。 |
| **IP 地址** | NAT 共享出口、DHCP 动态重分配、VPN 隧道。 |
| **设备序列号** | 虚拟设备或自动生成的序列号可能产生误导。 |

### 时间归一化与三值逻辑
- **强制统一到 UTC**：保留原始时间戳和时区；记录时间精度、采集延迟与时钟偏差（clock skew）；为时间容差窗口（如 `±2 s`、`±5 s`、`±10 s`）给出依据。
- **缺失数据与三值逻辑（Three-Valued Logic）**：
  - `TRUE`：有经验证的记录支撑。
  - `FALSE`：与现有记录明确矛盾。
  - `UNKNOWN`：日志缺失、不完整或未采集 —— **绝不可默默把 `UNKNOWN` 当成 `FALSE`**。
- **可辩护的证据矩阵（Evidence Matrix）**：每行对应一条*观测到的事件*（列：`source ID | raw time | UTC time | actor | action | object | device | hash | parser | confidence | notes`），严格区分“观测事实”、“解释”与“假设”。

## 4. 四类合取分析方法

1. **基于规则的过滤**：跨明确属性执行 `AND` 条件筛选。
2. **时间窗口关联（Temporal Joins）**：在有界时间间隔内连接多源事件。
3. **实体消歧（Entity Resolution）**：跨日志对齐同一主体/设备标识。
4. **图/关系分析（Link Analysis）**：构建节点（人、账号、主机、设备、文件、IP）与边（认证、访问、接入、上传），并在边上标注来源、时间与不确定性；切忌把“共享账号”等同于“已证实的自然人”。
5. **超级时间线重构**：融合文件系统、OS、应用与网络事件（如 `Plaso/log2timeline` + `Timesketch`），重点排查日志断层、冲突和调表痕迹。
6. **假设驱动检验**：同时列出竞争假设（`H1` / `H2` / `H3`），主动寻找**证伪证据**与证实证据。

## 5. 实战案例 — Project Atlas（虚构）

**背景**：`10:00–10:10 MYT` 期间，机密设计文件 `Atlas_Design.pdf` 疑似从笔记本 `LAB-LT07`（账号 `student01`）外泄。

### 观测到的合成证据记录
| 时间（MYT） | 来源 | 观测事件 |
| :--- | :--- | :--- |
| `09:58:40` | Identity | `student01` 交互式登录 `LAB-LT07` |
| `10:01:55` | USB | 序列号 `USB-7C2` 接入 `LAB-LT07` |
| `10:02:14` | Endpoint | `Atlas_Design.pdf` 在 `LAB-LT07` 被打开 |
| `10:03:10` | LNK | `LAB-LT07` 生成指向 `Atlas_Design.pdf` 的 LNK 记录 |
| `10:04:02` | Proxy | 向 `files.example.test` 发起 `24 MB POST` 请求 |
| `10:04:04` | Proxy | `student01` 会话收到 HTTP `200`（无载荷内容抓取） |
| `10:06:20` | USB | `USB-7C2` 从 `LAB-LT07` 断开 |

### 合取评估与结论分级
定义谓词：
- `A` = `student01` 在 `LAB-LT07` 处于登录会话
- `B` = `Atlas_Design.pdf` 在 `LAB-LT07` 被打开
- `C` = `USB-7C2` 在 `B` 发生期间处于接入状态
- `D` = 文件内容被写入 `USB-7C2`
- `E` = `POST` 上传载荷与 `Atlas_Design.pdf` 哈希一致

结果：**`A ∧ B ∧ C = TRUE`**（仅说明存在机会与时间重合），而 **`D` 与 `E` 均为 `UNKNOWN`**。

| 论断 | 判定 | 依据 |
| :--- | :---: | :--- |
| 1. `student01` 在文件访问前登录了 `LAB-LT07` | **Supported（有支撑）** | 身份日志直接记录（仍需考虑账号归属限制）。 |
| 2. 文件访问期间 `USB-7C2` 处于接入状态 | **Supported（有支撑）** | 落在插入与拔出时间窗内（需核查时钟偏差）。 |
| 3. `Atlas_Design.pdf` 被拷贝到了 `USB-7C2` | **Unknown（未知）** | 缺少目标 U 盘写入记录或内容哈希比对（`D` 未证实）。 |
| 4. `24 MB POST` 请求里包含 `Atlas_Design.pdf` | **Unknown（未知）** | 代理日志只有元数据，无载荷内容或服务端哈希（`E` 未证实）。 |

### 证据到结论的阶梯（Evidence-to-Claim Ladder）
1. **观测事实（Observation）**：`10:01:55` 发生 USB 接入。
2. **印证事件（Corroborated Event）**：访问 `Atlas_Design.pdf` 时 U 盘正连在电脑上。
3. **有支撑的推断（Supported Inference）**：技术上具备拷贝到 U 盘的条件。
4. **无依据的跳跃（Unsupported Leap — 严禁！）**：“`student01` 把文件拷进了 U 盘。”
- **下一步应补充提取的证据**：U 盘文件系统元数据/镜像、云端上传审计日志、目标内容哈希。

## 6. 工具链、误报/漏报与法庭报告规范

- **常用工具链**：Autopsy / The Sleuth Kit（文件系统分析）、Plaso / `log2timeline`（超级时间线）、Timesketch（协同时间线审查）、SQLite / Python `pandas`（透明过滤与关联）、Wireshark（数据包分析）。
- **误报（FP）与漏报（FN）权衡**：规则过宽易引入误报（如通用文件名误匹配），规则过严则在日志缺失或时钟偏移时造成漏报；投入使用前需在已知场景上验证。
- **可经受法庭审查的报告**：写明提取方式、哈希、工具及版本、精确谓词和局限性；严格区分**客观观测**与**专家推断**；如实披露替代解释与矛盾记录，保证其他鉴定人可复现。

## 7. 课堂快问快答（核心要点）

- **为什么 `A ∧ B` 不能推出 `A` 导致 `B`？** 合取只说明两个条件同时成立，不能证明因果机制，也未排除巧合或混淆因素。
- **用 IP 做关联的两个坑？** NAT 共享出口 IP、DHCP 动态重分配、VPN 代理。
- **缺失日志应该如何表示？** 记为 `UNKNOWN`（三值逻辑），绝不能静默当作 `FALSE`。
- **什么能证明文件内容确实到达了目的地？** 目标设备或服务端上的内容哈希匹配（如 SHA-256）或完整载荷/文件系统证据。
- **什么构成两个独立证据源？** 不同的采集视角或机制（如终端系统日志 vs 远端代理/服务器日志），而非两个工具解析同一份日志。

## Reference

- NIST SP 800-86: *Guide to Integrating Forensic Techniques into Incident Response*
- SWGDE 18-F-002-2.0: *Digital Evidence Collection*
- Casey et al. (2017): *CASE and Cyber-Investigation Interoperability*
- CASE Ontology Specification
