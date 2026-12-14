# CCSP 18 題錯題修復講義＋閃卡

> 版本：2026-11-21  
> 題庫：Pocket / CCSP  
> 原始成績背景：32/50 = 64%  
> 本次策略：**不把 taxonomy 題過度放大成 P0；只修 3 個 P1 cluster + OIDC grading anomaly + P2 零散術語。**

---

# 0. 本次診斷結論

這 18 題的整體方向：

- **不是核心 CCSP 知識崩掉**
- 多數錯誤屬於 `[T]`：terminology / taxonomy / abstraction
- 少數為 `[J]`：情境題最佳解判斷
- 1 題 OIDC 是明確 `[Q]` grading anomaly
- 1 題 Edge/Fog 帶有 `[T/Q]` 題庫 taxonomy 色彩
- Federation 等既有 Maintenance cluster **不重新開啟**

---

# 1. 重新整理後的優先級

| 優先度 | Cluster | 代表錯題 | 判定 |
|---|---|---|---|
| **P1** | CCSP taxonomy / standards / contracts | ITIL、MSA/SLA/SOW、SOC 2、ISO 31000、deployment model | 最大 cluster |
| **P1** | BC/DR test taxonomy | Parallel vs Simulation | Repeat，需要修 |
| **P1** | Edge/Fog + infrastructure terminology | Edge/Fog、Fibre Channel | Fog 題一題有 `[Q]` 成分 |
| **P2** | Misc terminology | honeynet、OODA、DRM、legal hold、QA | 零散，不值得專案式補強 |
| — | OIDC | grading defect | **撤銷，不算 knowledge gap** |

---

# 2. 18 題逐題分類

| # | Topic | 類型 | Repeat? | Previously Maintenance? | 1-line rule |
|---:|---|---|:---:|:---:|---|
| 1 | Fog vs Edge — onboard gateway | `[T/Q]` | Y | N | **Edge = device/sensor boundary；Fog = intermediate local gateway/aggregation layer；gateway 題有 taxonomy 灰區。** |
| 2 | ITIL Continual Service Improvement vs SLM | `[T/K]` | N | N | **Continual improvement = 持續改善服務/流程；SLM = 管 SLA 與服務等級。** |
| 3 | Fibre Channel / storage networking | `[T]` | Y | N | **Fibre Channel = dedicated SAN/storage fabric；CDN = content delivery。** |
| 4 | MSA vs SLA vs SOW | `[T]` | N | N | **MSA = umbrella agreement；SLA = measurable service levels；SOW = specific work/deliverables。** |
| 5 | Honeynet vs Honeypot | `[T]` | N | N | **One decoy = honeypot；multiple coordinated decoys = honeynet。** |
| 6 | Golden Image / VM patch lifecycle | `[J]` | Y | N | **Patch and validate the golden image before deployment；不要把 stale image 當正常起點。** |
| 7 | SOC 2 contractual assurance | `[T]` | Y | N | **SOC 2 report = independent assurance evidence；compliance obligation ≠ assurance report 本身。** |
| 8 | CSP assurance: SOC 2 vs self-assessment | `[J]` | Y | N | **Higher assurance → independent audit evidence beats self-assessment。** |
| 9 | QA vs Threat Modeling / SCM / Version Control | `[T]` | N | N | **QA = continuous quality/process assurance；threat modeling = attack-path/risk analysis。** |
| 10 | BC/DR testing — Parallel vs Simulation | `[T]` | Y | N | **Parallel = alternate environment actually runs alongside production；Simulation = scenario simulation。** |
| 11 | Edge vs Fog — sensor locality / minimum data travel | `[T]` | Y | N | **Minimum processing distance at sensor/device boundary → Edge。** |
| 12 | Cloud IAM strategy — User Education | `[J]` | N | N | **After IAM/SSO exists, user education is an ongoing control；vendor due diligence belongs before selection。** |
| 13 | OODA Loop vs Kill Chain / Cynefin | `[T]` | N | N | **Observe–Orient–Decide–Act = rapid iterative operational decision loop。** |
| 14 | ISO 31000 risk framework | `[T]` | Y | N | **ISO 31000 = risk management；27017 = cloud security；27018 = public-cloud PII。** |
| 15 | OIDC + Authorization Code Flow | `[Q]` | Y | **Y** | **OAuth 2.0 = delegated authorization；OIDC = authentication layer over OAuth 2.0；Authorization Code is an OAuth/OIDC flow。** |
| 16 | DRM Dynamic Policy Control | `[T]` | Y | N | **Dynamic policy = permissions can change after sharing；time-based revocation = automatic expiration。** |
| 17 | Legal Hold | `[T]` | N | N | **Legal hold suspends normal deletion/destruction for litigation/investigation。** |
| 18 | Cloud Deployment Model — Community Cloud | `[T]` | Y | N | **Public/private/community/hybrid = deployment models；IaaS = service model。** |

---

# 3. Cluster A — Standards / Contracts / Assurance

## 3.1 ITIL

### Continual Service Improvement / Continual Improvement

目的：

> 持續改善服務、流程、成效。

看到：

- improve over time
- optimize service/process
- continuous improvement
- lessons learned

→ **Continual Improvement**

### Service Level Management

目的：

> 管理 SLA 與服務水準。

看到：

- availability target
- response time
- uptime commitment
- SLA review
- service level target

→ **SLM**

### 最短口訣

```text
Improve the service
→ Continual Improvement

Measure/manage agreed service levels
→ Service Level Management
```

---

## 3.2 MSA / SLA / SOW

### MSA — Master Service Agreement

> 主契約 / umbrella agreement

管：

- legal terms
- liability
- confidentiality
- dispute resolution
- general commercial terms

### SLA — Service Level Agreement

> 可量測的服務承諾

例如：

```text
Availability = 99.95%
P1 response = 15 min
Recovery target = 4 hours
```

### SOW — Statement of Work

> 某個具體專案的工作內容與交付物

包括：

- scope
- deliverables
- timeline
- milestones
- acceptance criteria

### 一句話

```text
MSA = relationship framework
SLA = measurable service commitment
SOW = specific work
```

---

## 3.3 SOC 2

SOC 2：

> independent assurance report

不是：

> security certification like ISO 27001

也不是：

> vendor self-assessment

用途：

```text
Customer
↓
wants assurance about CSP controls
↓
SOC 2 report
```

### 考場判斷

```text
Independent third-party assurance?
→ SOC 2

Provider answers questionnaire itself?
→ Self-assessment

Strong assurance requirement?
→ Prefer independent evidence
```

---

## 3.4 ISO 31000

```text
ISO 31000
→ Risk Management

ISO 27017
→ Cloud Security Controls

ISO 27018
→ PII protection in public cloud

ISO 20000-1
→ IT Service Management
```

### 快速辨識

```text
Risk framework
→ 31000

Cloud security
→ 27017

Cloud privacy / PII
→ 27018

ITSM
→ 20000-1
```

---

## 3.5 Cloud Deployment Models

```text
Public
Private
Community
Hybrid
```

這四個是：

> **deployment models**

不要混：

```text
IaaS
PaaS
SaaS
```

這些是：

> **service models**

### Community Cloud

典型：

> 多個具有共同需求、法規或使命的組織共享。

例如：

- government agencies
- healthcare consortium
- universities

---

# 4. Cluster B — BC/DR Test Taxonomy

這次只需要修 test taxonomy，不要重讀整個 BC/DR。

## Tabletop

```text
Discuss
Walk through
No real failover
```

> 團隊坐下來討論「如果發生 X，我們怎麼做」。

## Simulation

```text
Simulated scenario
Procedures exercised
No real production interruption
```

比 tabletop 更具體，但不代表真的把 production workload 切過去。

## Parallel Test

```text
Production keeps running
+
Alternate/DR environment actually runs
```

重點：

> **兩邊同時存在**

因此：

> Parallel = alternate environment truly operates while production remains online.

## Full Interruption

```text
Production stops
↓
DR environment takes over
```

風險最高，但最接近真實災難。

## 四者一張表

| Test | Production stopped? | Alternate environment actually runs? |
|---|---:|---:|
| Tabletop | No | No |
| Simulation | No | Not necessarily |
| Parallel | No | **Yes** |
| Full interruption | **Yes** | **Yes** |

### 最短口訣

```text
Talk
→ Tabletop

Act out
→ Simulation

Run both
→ Parallel

Shut prod
→ Full interruption
```

---

# 5. Cluster C — Edge / Fog / Fibre Channel

## 5.1 Edge Computing

Edge：

> processing at or very near the data source/device.

例如：

```text
Camera
Sensor
Industrial controller
Vehicle device
Local endpoint
```

目的：

- reduce latency
- reduce bandwidth
- improve local autonomy
- reduce data travel

### Trigger

```text
sensor locality
minimum data travel
device boundary
immediate local decision
→ Edge
```

## 5.2 Fog Computing

Fog：

> intermediary local compute/aggregation layer between edge devices and centralized cloud.

例如：

```text
Sensors
↓
Local gateway
↓
Regional/local processing
↓
Cloud
```

Fog 常出現在：

- industrial IoT
- smart city
- gateway aggregation
- local preprocessing

## 5.3 Edge / Fog 灰區

工程實務中：

> local/onboard gateway 可能被合理描述為 edge device。

因此：

```text
"gateway = always fog"
```

不是絕對真理。

Pocket 若硬切：

```text
device/sensor → Edge
gateway → Fog
```

要知道這是：

> taxonomy simplification

所以 Q1：

> `[T/Q]`，低權重

而 Q11：

> minimum data travel at sensor boundary

則很明確：

> **Edge**

## 5.4 Fibre Channel

Fibre Channel：

> high-speed dedicated storage networking / SAN technology

常見：

```text
Server
↓
Fibre Channel HBA
↓
FC Switch
↓
SAN Storage
```

不要混 CDN：

> Content Delivery Network = cache/distribute content，不是 SAN。

### 最短口訣

```text
FC
→ SAN / storage fabric

CDN
→ content distribution
```

---

# 6. OIDC 題 — Grading Anomaly

這題不算 knowledge gap。

你原本選：

- ✅ Authorization Code Flow
- ✅ OIDC

而 explanation 本身又說：

- OIDC 是正確概念
- Authorization Code Flow 是適用流程

系統卻判 Incorrect。

因此：

> **[Q] grading anomaly + explanation technically imprecise**

不要因為這題 reopening Federation/IAM cluster。

---

# 7. OAuth 2.0 vs OIDC

## OAuth 2.0

核心：

> **Delegated Authorization**

問題：

> 「這個 application 可以代表 user 存取哪些 resource？」

例如：

```text
App
↓
access token
↓
Google Calendar API
```

OAuth 主要處理：

> resource access delegation

## OIDC

OpenID Connect：

> **Authentication / Identity layer on top of OAuth 2.0**

它加入：

```text
ID Token
User identity claims
```

回答：

> 「這個 user 是誰？」

### 最短區分

```text
OAuth 2.0
→ What can this app access?

OIDC
→ Who is the user?
```

---

# 8. Authorization Code Flow

Authorization Code Flow 原本是：

> OAuth 2.0 authorization flow

OIDC 也使用它。

典型：

```text
User
↓
Authorization Endpoint
↓
Authorization Code
↓
Backend exchanges code
↓
Access Token
(+ ID Token in OIDC)
```

### 重要

不要背：

> Authorization Code Flow 是 OIDC 專屬。

正確：

> **OIDC builds on OAuth 2.0 and can use Authorization Code Flow.**

---

# 9. Federation vs IdP vs OIDC

```text
Federation
→ cross-domain identity trust architecture

IdP
→ identity provider role

OIDC
→ federation/authentication protocol

OAuth 2.0
→ delegated authorization framework
```

### 最短圖

```text
User
↓
IdP / Authorization Server
↓
OIDC / OAuth flow
↓
RP / Client
```

---

# 10. P2 Misc Terminology

## Honeypot vs Honeynet

```text
One decoy host
→ Honeypot

Multiple coordinated decoy systems/network
→ Honeynet
```

## OODA Loop

```text
Observe
Orient
Decide
Act
```

用途：

> rapid iterative operational decision-making.

## DRM Dynamic Policy Control

```text
Dynamic Policy Control
→ permissions/rules can change after distribution

Automatic Expiration
→ access revoked based on time
```

## Legal Hold

Legal Hold：

> suspend normal deletion/destruction because data may be needed for litigation/investigation.

不要混：

```text
Chain of Custody
→ who handled evidence, when, how
```

## QA

QA：

> ongoing quality/process assurance

Threat Modeling：

> identify attack surfaces, threats, abuse paths

Version Control：

> manage source/revision history

SCM：

> manage software/configuration items and changes

---

# 11. 這次不應重新開啟的 Maintenance Cluster

以下不要因這 18 題重新拉回 P0：

```text
Federation core roles
IdP / RP
SSO
Basic IAM architecture
```

OIDC 題的錯誤：

> 是 grading defect

不是 federation knowledge failure。

---

# 12. 48–72 小時後的複習策略

不要今天 revenge-test。

只做：

```text
Map A
Standards / Contracts

Map B
BC/DR Tests

Map C
Edge / Fog / FC
```

48–72 小時後：

> 做 10–20 題陌生題

Gate：

```text
Standards/contracts
≥ 80%

BC/DR testing taxonomy
≥ 75%

Edge/Fog/FC
≥ 75%
```

若同一小 cluster 再錯兩題以上：

> 局部升 P0

否則維持 P1。

---

# 13. Flashcards

## Card 01
**Front:** ITIL Continual Improvement vs Service Level Management？  
**Back:** Continual Improvement = 持續改善服務/流程；SLM = 管 SLA 與 measurable service levels。

## Card 02
**Front:** MSA 是什麼？  
**Back:** Master Service Agreement；整體商務/法律關係的 umbrella agreement。

## Card 03
**Front:** SLA 是什麼？  
**Back:** Measurable service commitments，例如 availability、response time。

## Card 04
**Front:** SOW 是什麼？  
**Back:** Specific work scope、deliverables、timeline、acceptance criteria。

## Card 05
**Front:** SOC 2 最短定義？  
**Back:** Independent assurance report on service-organization controls。

## Card 06
**Front:** Self-assessment vs SOC 2，哪個 assurance 較強？  
**Back:** SOC 2，因為是 independent third-party assurance。

## Card 07
**Front:** ISO 31000？  
**Back:** Risk Management。

## Card 08
**Front:** ISO 27017？  
**Back:** Cloud Security Controls。

## Card 09
**Front:** ISO 27018？  
**Back:** Public-cloud PII/privacy。

## Card 10
**Front:** ISO 20000-1？  
**Back:** IT Service Management。

## Card 11
**Front:** Public/Private/Community/Hybrid 是什麼？  
**Back:** Cloud deployment models。

## Card 12
**Front:** IaaS/PaaS/SaaS 是什麼？  
**Back:** Cloud service models。

## Card 13
**Front:** Community Cloud？  
**Back:** Organizations with shared mission/regulatory/security needs share a cloud environment。

## Card 14
**Front:** Tabletop test？  
**Back:** Discussion/walk-through；不實際 failover。

## Card 15
**Front:** Simulation test？  
**Back:** Simulated scenario/procedures；通常不真正讓 alternate site 接管 production。

## Card 16
**Front:** Parallel test？  
**Back:** Alternate environment actually runs while production remains online。

## Card 17
**Front:** Full interruption test？  
**Back:** Production stopped and DR environment takes over。

## Card 18
**Front:** BC/DR 四種 test 口訣？  
**Back:** Talk = Tabletop；Act out = Simulation；Run both = Parallel；Shut prod = Full interruption。

## Card 19
**Front:** Edge Computing？  
**Back:** Processing at/very near device or sensor boundary。

## Card 20
**Front:** Fog Computing？  
**Back:** Intermediate local aggregation/processing layer between edge and cloud。

## Card 21
**Front:** Minimum data travel at sensor → ?  
**Back:** Edge。

## Card 22
**Front:** Gateway 一定等於 Fog 嗎？  
**Back:** 不一定；工程上可屬 edge/fog 灰區，Pocket 常用 gateway = fog 做 taxonomy 簡化。

## Card 23
**Front:** Fibre Channel？  
**Back:** Dedicated high-speed SAN/storage fabric technology。

## Card 24
**Front:** CDN？  
**Back:** Content Delivery Network；cache/distribute content，不是 storage fabric。

## Card 25
**Front:** Honeypot vs Honeynet？  
**Back:** One decoy = honeypot；multiple decoys/network = honeynet。

## Card 26
**Front:** OODA？  
**Back:** Observe → Orient → Decide → Act。

## Card 27
**Front:** Dynamic Policy Control vs Automatic Expiration？  
**Back:** Dynamic Policy = permissions/rules change；Automatic Expiration = time-based revocation。

## Card 28
**Front:** Legal Hold？  
**Back:** Suspend normal data deletion/destruction for legal/investigative preservation。

## Card 29
**Front:** OAuth 2.0？  
**Back:** Delegated authorization。

## Card 30
**Front:** OIDC？  
**Back:** Authentication/identity layer on top of OAuth 2.0。

## Card 31
**Front:** OAuth vs OIDC 一句話？  
**Back:** OAuth = what can the app access；OIDC = who is the user。

## Card 32
**Front:** Authorization Code Flow 是 OIDC 專屬嗎？  
**Back:** 否；它是 OAuth 2.0 flow，OIDC 也使用它。

## Card 33
**Front:** Federation vs IdP？  
**Back:** Federation = cross-domain trust architecture；IdP = identity-asserting role/component。

## Card 34
**Front:** OIDC 那題要算 knowledge gap 嗎？  
**Back:** 不算；grading anomaly，撤銷，不 reopening Federation。

## Card 35
**Front:** QA vs Threat Modeling？  
**Back:** QA = quality/process assurance；Threat Modeling = identify threats/attack paths。

---

# 14. 最後 10 條

1. **Standards/contracts 是 P1，不是 P0。**
2. **BC/DR test taxonomy 是 P1。**
3. **Edge/Fog 是 P1，但 onboard gateway 題有 `[T/Q]` 成分。**
4. **OIDC 題撤銷，不計入 gap。**
5. **ITIL CSI 是 `[T/K]`，不是大型 knowledge hole。**
6. **SOC 2 = independent assurance evidence。**
7. **Parallel = DR site really runs while production stays online。**
8. **Edge = sensor/device boundary；Fog = intermediate local layer。**
9. **OAuth 2.0 = authorization；OIDC = authentication/identity。**
10. **這次 64% 是黃燈，不是核心 CCSP 知識紅燈。**
