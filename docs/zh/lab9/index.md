# lab9实验笔记

本实验为 **电子邮件取证（Email Forensics）与钓鱼邮件分析**：学习查看原始邮件头（`Message details`）、从下往上追踪 `Received` 服务器路由链、校验 SPF/DKIM/DMARC 与 Microsoft Exchange 反垃圾邮件字段、对比真实的校内邮件与伪造的钓鱼邮件，并结合钓鱼模拟网站训练识别社会工程学特征。

## 1. 电子邮件取证核心头部字段

在 Outlook（网页版或客户端）中，通过 **查看 → 查看邮件详细信息（View message details）**（或 **文件 → 属性 → Internet 邮件头**）提取原始邮件头。分析 `Received:` 路由链时**务必从下往上读**（最底部是最初发出邮件的服务器，最顶部是收件方最终服务器）。

| 头部字段 | 取证含义 |
| :--- | :--- |
| `Received:` | 逐跳邮件服务器转发记录，包含主机名、IP、TLS 加密和时间戳（**从下往上读**）。 |
| `From:` 与 `Return-Path:` | `From:` 是显示的发件人（极易伪造）；`Return-Path:` 是 SMTP 信封发件人（`MAIL FROM`），用于退信和 SPF 校验。 |
| `Message-ID:` | 源发件服务器生成的唯一 ID，常常直接暴露真实发信域名（如 `@emkei.cz`）。 |
| `Received-SPF:` | 检查实际发信 IP 是否在发件域名的 DNS SPF 白名单内（`Pass` / `Fail` / `SoftFail` / `None`）。 |
| `Authentication-Results:` | 收件网关汇总的综合认证结果（`spf`、`dkim`、`dmarc`、`compauth`）。 |
| `X-MS-Exchange-Organization-AuthAs:` | `Internal` 表示内部已认证租户发信；`Anonymous` 表示外部未认证匿名投递。 |
| `X-MS-Exchange-Organization-MessageDirectionality:` | `Originating`（组织内部发出）对比 `Incoming`（外部传入）。 |
| `X-MS-Exchange-Organization-SCL:` | 微软垃圾邮件置信等级（`-1` 跳过，`0–1` 正常，`5–6` 垃圾邮件，`9` 高置信度垃圾邮件）。 |
| `X-Forefront-Antispam-Report:` | 包含真实客户端 IP（`CIP`）、国家/地区（`CTRY`）、`HELO`/`PTR`、判定结果（`SFV:NSPM` 正常 vs `SFV:SPM` 垃圾）及分类（`CAT:NONE` vs `CAT:PHISH`）。 |

### 三大邮件认证协议
- **SPF（Sender Policy Framework）**：通过 DNS TXT 记录声明哪些 IP/服务器有权代表该域名发信。
- **DKIM（DomainKeys Identified Mail）**：在邮件头加入加密数字签名（`DKIM-Signature`），验证邮件确实由该域名签发且传输过程未被篡改。
- **DMARC**：在 SPF/DKIM 校验及域名对齐失败时，告知收件服务器如何处置（`none` / `quarantine` / `reject`）。

## 2. 案例 A — 伪造的钓鱼邮件（Phishing Email）

**主题**：`CYS301 Sep 25 TOP URGENT! Student Email login credentials required`

![钓鱼邮件样本](../../images/lab9/01-phishing-email.png)

### 正文与社工红旗特征
- **仿冒发件地址**：显示为 `"Teh Jia Yew" <jiayew.teh.ac.staff@xmu.edu.my>`，刻意多加了 `.ac.staff`，与真实教职工邮箱 `jiayew.teh@xmu.edu.my` 不符。
- **制造紧迫感与恐吓**：标题使用 `TOP URGENT!`，要求 24 小时内提交，并威胁不配合会导致期末挂科（`F grade at end of semester`）。
- **凭据窃取链接**：直接要求学生点击外部 Google Form（`https://forms.google.com/hzddac`）提交邮箱密码；正规教职工和 IT 部门绝不会索要账号密码。

### 邮件头取证证据（`message-details`）

```text
Received: by emkei.cz (Postfix, from userid 33) id B26C93D1B; Mon, 17 Nov 2025 16:01:57 +0100 (CET)
Received: from emkei.cz (114.29.236.247) by SG2PEPF000B66CB.mail.protection.outlook.com ...
Message-Id: <20251117150157.B26C93D1B@emkei.cz>
Received-SPF: Fail (protection.outlook.com: domain of xmu.edu.my does not designate 114.29.236.247 as permitted sender) client-ip=114.29.236.247; helo=emkei.cz;
Authentication-Results: spf=fail (sender IP is 114.29.236.247) smtp.mailfrom=xmu.edu.my; dkim=none; dmarc=none; compauth=fail reason=601
X-MS-Exchange-Organization-MessageDirectionality: Incoming
X-MS-Exchange-Organization-AuthAs: Anonymous
X-MS-Exchange-Organization-SCL: 5
X-Forefront-Antispam-Report: CIP:114.29.236.247;CTRY:HK;LANG:en;SCL:5;SFV:SPM;H:emkei.cz;PTR:emkei.cz;CAT:PHISH;DIR:INB;
```

**关键实锤**：
1. **直接暴露伪造发信平台**：最底层 `Received:` 与 `Message-Id` 均明确指向 **`emkei.cz`**（知名免费在线伪造邮件网站），由 Web 进程 `Postfix (from userid 33)` 投递，直接戳穿了伪造的 `X-Mailer: Microsoft Office Outlook`。
2. **源 IP 与时区异常**：发信 IP 为 `114.29.236.247`（`CTRY:HK`，时区 `+0100 CET`），并非微软 365 / XMUM 服务器（`+0800`）。
3. **SPF 与综合认证失败**：`spf=fail`、`compauth=fail reason=601`（`xmu.edu.my` 未授权 `114.29.236.247` 发信）。
4. **Exchange 判定**：`AuthAs: Anonymous`、`MessageDirectionality: Incoming`、`SCL: 5`、`SFV:SPM`，且被直接标记为 **`CAT:PHISH`**。

## 3. 案例 B — 真实的校内官方邮件（Authentic Email）

**主题**：`Promotion from XMUM Clubs & Societies`

![真实邮件样本](../../images/lab9/02-authentic-email.png)

### 邮件头取证证据（`authentic-message-details`）

```text
Received: from KL1PR02MB5251.apcprd02.prod.outlook.com ([fe80::8b6a:7299:22af:41f7]) by KL1PR02MB5251.apcprd02.prod.outlook.com with mapi ...
Received: from KL1PR02MB5251.apcprd02.prod.outlook.com by TYNPR02MB9424.apcprd02.prod.outlook.com with HTTP via P2P ...
From: Extra-Curricular Activities <ECA@xmu.edu.my>
Return-Path: ECA@xmu.edu.my
Message-ID: <KL1PR02MB52513D91532AB87C146005A29D4D2@KL1PR02MB5251.apcprd02.prod.outlook.com>
X-MS-Exchange-Organization-MessageDirectionality: Originating
X-MS-Exchange-Organization-AuthAs: Internal
X-MS-Exchange-Organization-AuthMechanism: 04
X-MS-Exchange-Organization-SCL: 1
X-Forefront-Antispam-Report: ... SCL:1;SFV:NSPM;CAT:NONE;DIR:INT;
```

**关键特征**：
- 通过校内 Microsoft 365 Exchange Online 内部服务器（`*.apcprd02.prod.outlook.com`）经 `mapi` 认证发出。
- `AuthAs: Internal`、`MessageDirectionality: Originating`、`DIR:INT`、`SCL: 1`、`SFV:NSPM`（非垃圾邮件）、`CAT:NONE`。
- `Return-Path`（`ECA@xmu.edu.my`）与 `From` 完全一致，正文为正常校园活动通知，无索要密码或威胁话术。

## 4. 真伪邮件核心字段对比

| 对比维度 | 真实邮件（`ECA@xmu.edu.my`） | 钓鱼邮件（`CYS301 TOP URGENT`） |
| :--- | :--- | :--- |
| **源发件服务器** | `KL1PR02MB5251.apcprd02.prod.outlook.com`（`mapi`） | `emkei.cz`（`114.29.236.247`，`Postfix userid 33`） |
| **`Message-ID` 域名** | `KL1PR02MB5251.apcprd02.prod.outlook.com` | `emkei.cz` |
| **流向（Directionality）** | `Originating`（`DIR:INT` 内部） | `Incoming`（`DIR:INB` 外部传入） |
| **`AuthAs`** | `Internal`（内部认证） | `Anonymous`（匿名未认证） |
| **SPF / CompAuth** | 内部租户直发（无外部 SPF 失败） | `spf=fail`，`compauth=fail reason=601` |
| **SCL / 反垃圾判定** | `SCL: 1`，`SFV:NSPM`，`CAT:NONE` | `SCL: 5`，`SFV:SPM`，**`CAT:PHISH`** |
| **正文特征** | 正常校园活动宣传，官方落款 | 强紧迫感 + 挂科威胁 + 外部表单套取密码 |

## 5. 课堂钓鱼模拟练习 — CanIPhish Simulator

教授在课上还演示了 **CanIPhish** 的交互式钓鱼邮件模拟平台：

- [CanIPhish 钓鱼邮件模拟器 — Remitly Large Payment Sent](https://caniphish.com/email-phishing-simulator?email=Remitly-Large-Payment-Sent#emailTitle)

该模板展示了典型的**金融恐慌型钓鱼套路**：
- 冒充正规跨境汇款平台 **Remitly**，声称你的账户刚刚发起了一笔大额转账。
- 利用**资金损失恐慌**和**紧迫感**诱导收件人点击邮件中的“取消/查看交易”链接，从而跳转到伪造的登录页窃取账号凭据。
- **核验原则**：收到异常大额扣款或账户警告邮件时，切勿直接点击邮件链接；应检查发件域名与链接真实指向，并自行打开官方 App 或手动输入官网地址登录核实。

## Reference

- [CanIPhish Email Phishing Simulator (Remitly Template)](https://caniphish.com/email-phishing-simulator?email=Remitly-Large-Payment-Sent#emailTitle)
- [Microsoft Learn — 反垃圾邮件标头说明](https://learn.microsoft.com/en-us/defender-office-365/message-headers-eop-mdo)
- [MXToolbox 邮件头在线分析工具](https://mxtoolbox.com/EmailHeaders.aspx)
