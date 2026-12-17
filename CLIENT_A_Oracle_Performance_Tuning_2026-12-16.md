![Poster: Oracle Database performance tuning for Client A, single-core CPU saturation caused by a degraded SQL execution plan](client_a_oracle_performance_tuning_2026_12_16_poster.png)

<div align="center">

# Client A — Oracle Database Performance Tuning Report

### Single-core 100% CPU caused by a degraded SQL execution plan

![Ticket](https://img.shields.io/badge/Ticket-TKT--001-0052CC)
![Database](https://img.shields.io/badge/Oracle-11g%20Standard%20Edition-F80000?logo=oracle&logoColor=white)
![OS](https://img.shields.io/badge/OS-Oracle%20Linux%206-EE0000?logo=linux&logoColor=white)
![Status](https://img.shields.io/badge/Status-In%20progress-F9A825)
![Version](https://img.shields.io/badge/Version-1.0-2E7D32)

| | |
|---|---|
| **Author** | Kusnandar Rohim |
| **Date** | 2026-12-16 (December 16, 2026) |
| **Ticket** | TKT-001 (internal ticket system) |
| **System** | Server `dbserver01` · application `erp_app.exe` (Client A) · schema `APP_A_LIVE` |
| **Classification** | Public (anonymized) |
| **Version / status** | 1.0 · Living document: root cause identified, stop-gap applied and validated, permanent fix pending |

</div>

## Key Problem and Resolution

| Topic | Summary |
|---|---|
| **Key problem** | SQL `q_main01` runs with a degraded execution plan (child cursor 5, plan hash `1699937382`) that costs about **805,000** logical reads per execution; the good plans cost **2,700-3,100**. The plan was fixed by the first bind values seen after a statistics run (a customer with 53 orders) and is then reused for the largest customer (6,237 orders). One CPU core stays at 100% for tens of minutes. |
| **Resolution** | **Stop-gap applied:** the cursor was purged to force a new hard parse (validated: new child cursor 0 uses the good plan, about 410 gets per execution). **Permanent resolution:** add the `NO_EXPAND` hint, or rewrite the `OR` condition, in the PL/SQL source that contains the SQL (the object is still to be located). |
| **Resolution status** | **Partially resolved.** Stop-gap applied and validated; permanent fix pending (details in Sections 1.2 and 9). |

> [!NOTE]
> Diagrams in this report are written in **Mermaid**. They render natively on GitHub and GitLab, and in VS Code with a Mermaid preview extension. If a diagram shows as code, open the file in one of those viewers.

---

<a id="document-control"></a>

## Document Control

### Document information

| Field | Value |
|---|---|
| Document title | Client A - Oracle Database Performance Tuning Report |
| Document type | Performance tuning and root-cause analysis report |
| Author | Kusnandar Rohim |
| Creation date | 2026-12-16 |
| Current version | 1.0 |
| Related ticket | TKT-001 (internal ticket system) |
| Language / format | English / Markdown (`.md`) |
| File name | `CLIENT_A_Oracle_Performance_Tuning_2026-12-16.md` |
| Repository folder | `tunning_performance_client_a` |
| Systems covered | Oracle Database 11g Standard Edition (server `dbserver01`), `erp_app.exe`, schema `APP_A_LIVE` |
| Intended audience | Database administrators, Client A application owners, engineers maintaining the Oracle server |

### Review and approval

| Role | Name | Status |
|---|---|---|
| Author | Kusnandar Rohim | Prepared |
| Reviewer | Not yet assigned | Pending |
| Approver | Not yet assigned | Pending |
| Distribution | Public (anonymized) | Pending |

### Revision history

| Version | Date | Author | Description |
|---|---|---|---|
| 0.1 | 2026-12-16 | Kusnandar Rohim | Initial version: investigation, root cause, stop-gap purge, remediation plan |
| 0.2 | 2026-12-16 | Kusnandar Rohim | Restructured as a formal report; added ticket TKT-001, diagrams, confidence matrix and impact assessment |
| 0.3 | 2026-12-16 | Kusnandar Rohim | Removed emoji icons; status is now written as text labels |
| 0.4 | 2026-12-16 | Kusnandar Rohim | Added Key Problem and Resolution (cover page summary and Sections 1.1-1.2) |
| 0.5 | 2026-12-16 | Kusnandar Rohim | Purge validated: new child 0, plan hash 3568681976, 410 gets per execution; CPU peaks now short, maximum 65%. Added Section 7.4 contingency action plan with priorities |
| 0.6 | 2026-12-16 | Kusnandar Rohim | Measured `q_conf01` (T_CONFIG): 730.6 executions per second, 0.2 gets and 0.01 ms per execution, about 0.7% of one core; not a cause of the CPU problem (correction of an earlier assumption). Session 1180 sampled via A.1 |
| 0.7 | 2026-12-17 | Kusnandar Rohim | Day-2 monitoring: good plan still in use at 10:20; 06:00-07:10 busy phase recurred without `q_main01`; database scheduler jobs excluded |
| 0.8 | 2026-12-17 | Kusnandar Rohim | Added automatic activity capture for the 06:00-07:30 window (Appendix A.15) and the first test samples |
| 0.9 | 2026-12-17 | Kusnandar Rohim | Consistency fixes: conclusion and recurrence risk updated to the validated purge; data collection dates, appendix range, file and folder names corrected; `mkdir -p` added to the capture script listing |
| 1.0 | 2026-12-17 | Kusnandar Rohim | Anonymized for publication: organization, application, server, ticket, database object names, SQL IDs, customer codes and paths replaced with placeholders |

### Update policy

This is a living document. It is updated when new evidence arrives (for example, the result of the purge validation or the location of the PL/SQL source). Each update increments the version and adds a line to the revision history. Statements that were later disproved are **not** deleted; they are recorded in Section 5.4.

### Legend

| Label | Meaning |
|---|---|
| Confirmed | Supported by measured data from the database or the operating system |
| Strong inference | Reasoned from measured data but not directly measured |
| Unconfirmed | Not yet supported by data |
| Rejected | Hypothesis disproved by data |
| Correction | An earlier statement that was revised |
| Low / Medium / High | Risk, impact or priority rating |
| Pending | Waiting for an action or an input |

All times are server local time on 2026-12-16 unless stated otherwise. All names that could identify the organization (application, server, schema, tables, indexes, functions, SQL IDs, customer codes, ticket and paths) are replaced with placeholders.

---

## Table of Contents

| # | Section |
|---|---|
| 1 | [Executive Summary](#s1) |
| 2 | [Introduction](#s2) |
| 3 | [Methodology and Environment](#s3) |
| 4 | [Findings](#s4) |
| 5 | [Analysis](#s5) |
| 6 | [Actions Taken](#s6) |
| 7 | [Recommendations](#s7) |
| 8 | [Validation and Monitoring](#s8) |
| 9 | [Open Items](#s9) |
| 10 | [Conclusion](#s10) |
| A | [Appendix A - Query Reference](#appendix-a) |
| B | [Appendix B - Key Data Tables](#appendix-b) |
| C | [Appendix C - Glossary](#appendix-c) |
| 11 | [References](#s11) |

### List of figures

| Figure | Title | Section |
|---|---|---|
| Figure 1 | Investigation approach | 3.1 |
| Figure 2 | CPU busy phases on 2026-12-16 | 4.2 |
| Figure 3 | Child cursors of SQL `q_main01` | 4.5 |
| Figure 4 | Plan strategy: good plan vs. bad plan | 4.6 |
| Figure 5 | How a new plan is created (rolling invalidation) | 4.9 |
| Figure 6 | Root cause chain | 5.1 |
| Figure 7 | Remediation roadmap | 7.2 |
| Figure 8 | Validation decision flow | 8.1 |

---

<a id="s1"></a>

## 1. Executive Summary

### 1.1 Key Problem

| Aspect | Key point |
|---|---|
| Problem | One Oracle process (SID 100, `erp_app.exe`) at 100% of one core during busy phases of about 75-90 minutes; the server itself was never overloaded |
| Where | SQL `q_main01` (static SQL inside PL/SQL), child cursor 5 |
| Key cause | The plan is chosen by bind peeking at the first hard parse and then shared by all customers. The OR-expansion plan reads all orders of a customer first and filters the order date late |
| Why it is costly | The cost depends on customer size: 53 orders (peeked) vs. 6,237 orders (largest customer), about 123 logical reads per order |
| Why it can recur | The daily 10:00 statistics job triggers rolling invalidation; each re-parse is a new draw of the plan |
| Key evidence | 805,508 gets per execution (child 5) vs. 2,738 and 3,087 (children 1 and 4); `ROLL_INVALID_MISMATCH = Y` on all children; `IS_BIND_SENSITIVE = N` |

### 1.2 Resolution

| Step | Type | Description | Status |
|---|---|---|---|
| 1 | Stop-gap | Purge the cursor of `q_main01` with `DBMS_SHARED_POOL.PURGE` to force a new hard parse | Done; validated |
| 2 | Validation | When ERP App runs again, check `gets_per_exec` of the new child cursor; purge again if it is bad (Section 8) | Done: new child 0 is good (410 gets per execution) |
| 3 | Permanent fix | Locate the PL/SQL object containing the SQL (Appendix A.11); add the `NO_EXPAND` hint or rewrite the `OR` condition; release under the owners' approval | Pending |
| 4 | Hardening | Backlog items: bind variables, caching of configuration lookups, batch row locking (Section 4.11) | Backlog |

> [!IMPORTANT]
> **Resolution status: partially resolved.** The problem is considered closed only when the success criteria in Section 2.7 are met with the permanent fix in place. The stop-gap alone does not prevent a bad plan from being created again.

### 1.3 At a glance

| Item | Result |
|---|---|
| Ticket | TKT-001 |
| Symptom | One Oracle server process (PID 2474, `erp_app.exe` session) at **100% of one CPU core**, in busy phases of about 75-90 minutes |
| Server capacity | Not exhausted: overall CPU stayed below about 8% on 14 cores |
| Culprit | SQL `q_main01` (static SQL inside PL/SQL), child cursor 5, plan hash `1699937382` |
| Cost of bad plan | About **805,000** logical reads per execution vs. **2,700-3,100** for the good plans (about 260-290 times more) |
| Root cause | The plan is fixed by the **first bind values** seen at hard parse (after rolling invalidation from the daily 10:00 statistics job) and then reused for every customer, including the largest one |
| User impact | No blocked sessions found; long-running ERP App batch work (about 75-90 minutes per run). Business impact to be confirmed in TKT-001 |
| Mitigation applied | Cursor purged with `DBMS_SHARED_POOL.PURGE` (stop-gap) |
| Status | Purge **validated**: new child 0 uses plan hash `3568681976` (the good plan), 430 executions, 410 gets per execution, 2 s CPU |
| Permanent fix | Add the `NO_EXPAND` hint (or rewrite the `OR` condition) in the PL/SQL source |

### 1.4 Summary

The Client A session (SID 100) repeatedly saturated one core. The cause was **not** the server size, disk I/O or memory. It was a bad execution plan: the optimizer built a plan for a small customer (53 orders) that starts from all orders of the customer and filters the order date late. When ERP App later ran the same cursor for the largest customer (6,237 orders), each execution needed hundreds of thousands of logical reads, and the SQL was executed more than a thousand times.

> [!IMPORTANT]
> The bad plan is created by chance each time the cursor is re-parsed after a statistics run. Purging the cursor only re-rolls the dice. The **permanent fix is a hint or rewrite in the PL/SQL source**, which has to be located (Section 9, item 2).

> [!WARNING]
> Oracle 11g **Standard Edition** has no AWR/ASH, and SQL Plan Management is probably unavailable. Do not plan the fix around those features.

---

<a id="s2"></a>

## 2. Introduction

### 2.1 Background

The Client A application, ERP Application (ERP App, `erp_app.exe`), connects to an Oracle Database 11g Standard Edition instance on the server `dbserver01` (Oracle Linux 6, 14 CPUs, about 126 GiB of memory) and works in the schema `APP_A_LIVE`. The database serves live users, so transactions can be in progress at any time, and there is **no separate test environment**.

This working folder (`tunning_performance_client_a`) holds the work for **tuning the performance of Client A**. It was empty at the start; all findings come from live diagnostics on the production server (operating-system tools and database views), not from application source code.

### 2.2 Reported problem

| Item | Description |
|---|---|
| Ticket | **TKT-001** (internal ticket system) |
| Observed symptom | An Oracle server process was at **100% CPU** in `top` (PID 2474, owner `oracle`) |
| First observation | 2026-12-16 about 11:01, after 42 min 41 s of accumulated CPU time |
| Affected application | `erp_app.exe` (Client A), database user `APP_A_LIVE` |
| Behavior over time | Busy phases of about 75-90 minutes alternating with idle phases (`sar` history) |
| Observed impact | Long-running ERP App batch work; one core fully used. No blocked sessions found |
| Reporter / time reported | To be completed by the author |
| User complaint (wording, business impact) | To be completed by the author (from ticket TKT-001) |

### 2.3 Problem statement

> Why does a single Oracle server process, serving Client A, consume 100% of one CPU core for tens of minutes at a time, and how can this be stopped from recurring without disrupting live users?

### 2.4 Objectives

| # | Objective |
|---|---|
| 1 | Identify which database session and SQL statement consume the CPU |
| 2 | Determine the technical root cause |
| 3 | Apply a low-risk mitigation that does not disturb running transactions |
| 4 | Recommend a permanent fix compatible with 11g Standard Edition |
| 5 | Define how to validate the result and monitor for recurrence |

### 2.5 Scope

| In scope | Out of scope |
|---|---|
| CPU behavior of the Oracle server process serving ERP App | Source code of `erp_app.exe` (not in this repository) |
| SQL, plans, statistics and cursors in the database | Network and client-side analysis |
| Operating-system CPU history (`top`, `sar`) | Hardware sizing |

### 2.6 Constraints

| Constraint | Consequence |
|---|---|
| Live production, users transacting | Every action must be low-risk and, where possible, reversible |
| No test environment | Changes cannot be rehearsed; use small, reversible steps |
| Oracle 11g Standard Edition | AWR, ASH and Tuning Pack must not be used; SPM probably unavailable |
| SQL is static SQL inside PL/SQL | The fix belongs in database source, not in `erp_app.exe` |

### 2.7 Success criteria

| Criterion | Measure |
|---|---|
| Problem SQL runs with a good plan | `gets_per_exec` stays in the low thousands, not hundreds of thousands |
| No single-core saturation by this SQL | `top` and `sar -P ALL` during ERP App runs |
| Shorter ERP App runs | Compared with the 75-90 minute runs seen on 2026-12-16 (no earlier baseline is available) |
| No impact on users | No blocked sessions, no new errors, no rolled-back transaction caused by the change |

---

<a id="s3"></a>

## 3. Methodology and Environment

### 3.1 Approach

```mermaid
flowchart LR
    A["1. Observe OS<br/>top, sar"] --> B["2. Map PID to session<br/>V$PROCESS, V$SESSION"]
    B --> C["3. Find heavy SQL<br/>V$SQL"]
    C --> D["4. Compare plans<br/>DBMS_XPLAN"]
    D --> E["5. Explain the cause<br/>binds, statistics, invalidation"]
    E --> F["6. Mitigate and plan the fix<br/>purge, hint"]
```

*Figure 1 - Investigation approach*

| Phase | Activity | Result |
|---|---|---|
| 1 | Observe the operating system | One core saturated, user-mode CPU, no I/O wait |
| 2 | Map the OS process to a database session | SID 100, `erp_app.exe`, SQL `q_main01` |
| 3 | Find the heaviest SQL | One child cursor is about 260-290 times costlier than the others |
| 4 | Compare execution plans | OR-expansion plan driven by customer size |
| 5 | Explain why the bad plan exists | Bind peeking at re-parse after rolling invalidation |
| 6 | Mitigate and plan the permanent fix | Cursor purged; hint in PL/SQL source recommended |

### 3.2 Environment

| Item | Value |
|---|---|
| Database | Oracle Database 11g **Standard Edition** |
| Operating system | Oracle Linux 6, kernel `UEK (x86_64)` |
| Server name | `dbserver01` |
| CPU | 14 logical CPUs |
| Memory | 132,035,712 KB total (about 126 GiB); about 103 GiB used as file cache |
| Swap | 33,554,428 KB (32 GiB); about 7 GiB used, no active swapping observed |
| Uptime | 258 days at the time of the investigation |
| Application session | user `APP_A_LIVE`, program/module `erp_app.exe` |

### 3.3 Tool availability in Standard Edition

| Tool / feature | Status | Note |
|---|---|---|
| `top`, `sar` (sysstat) | Available | Used for OS analysis |
| `V$SQL`, `V$SQL_PLAN`, `V$SQL_SHARED_CURSOR`, `DBMS_XPLAN` | Available | Core diagnostics |
| `DBA_TAB_STATS_HISTORY`, `DBMS_STATS`, `DBMS_SHARED_POOL` | Available | Statistics history and purge |
| Statspack | Possibly | Only if the `PERFSTAT` schema was installed (not verified) |
| AWR (`DBA_HIST_*`), ASH, `V$SQL_MONITOR`, SQL Tuning Advisor | Not licensed | Diagnostics/Tuning Pack, Enterprise Edition |
| SQL Plan Management (baselines) | Probably not available | Believed to be Enterprise Edition in 11g; **not verified**. If `DBMS_SPM` raises `ORA-00439`, stop |

### 3.4 Data sources

All data were collected on 2026-12-16 and 2026-12-17 from the production server `dbserver01`. The full list is in Section 11.3.

### 3.5 Conventions

*Gets / exec* means buffer gets (logical reads) per execution from `V$SQL`. `A.n` and `B.n` refer to queries and data tables in the appendices.

---

<a id="s4"></a>

## 4. Findings

### 4.1 Operating-system observation (`top`)

| Snapshot | Load average | CPU state | Process 2474 | Remarks |
|---|---|---|---|---|
| 11:01:01 | 1.02 / 1.00 / 0.94 | 7.4% user, **91.8% idle**, 0.2% iowait | **100%** CPU, 42:41 CPU time | RES 3.1 GB = SHR 3.1 GB |
| 11:03:45 | 1.07 / 1.07 / 0.98 | Only **Cpu10** busy (87.3% user); 13 other cores about 100% idle | 99.8%, 45:22 CPU time | Memory and swap unchanged |
| 11:26:49 | 0.22 / 0.35 / 0.70 | **98.5% idle** | not in the list | PID 2802 at 13.6% |

**Interpretation**

- Confirmed: "100%" refers to **one core**, not the whole server (14 cores).
- Confirmed: The time is in **user mode** with almost no system time or I/O wait: the process is CPU-bound.
- Strong inference: `RES` equal to `SHR` means the memory is almost entirely shared SGA; the process has no large private PGA, which points to repeated logical reads rather than large sorts or hash joins.

### 4.2 CPU history (`sar`, 2026-12-16)

One core equals about 7.1% of 14 cores. `sar` timestamps mark the end of each 10-minute interval, so times are approximate (about ±10 minutes).

```mermaid
gantt
    title CPU busy phases on 2026-12-16 (one core saturated)
    dateFormat HH:mm
    axisFormat %H:%M
    section Busy phases
    Phase 1 - about 75 min :crit, p1, 06:00, 75m
    Phase 2 - about 90 min :crit, p2, 09:50, 90m
    section Observations
    top - PID 2474 at 100 percent :milestone, o1, 11:01, 0m
    top - CPU back to idle :milestone, o2, 11:26, 0m
```

*Figure 2 - CPU busy phases on 2026-12-16*

| Period | Overall CPU (user) | Equivalent | Assessment |
|---|---|---|---|
| About 06:00 - 07:15 | about 7% | ≈ 1 core for about 75 min | saturated core |
| About 09:50 - 11:20 | 4.5 - 7.4% | ≈ 0.65 - 1 core for about 90 min | saturated core |
| All other periods | 0.04 - 0.1% | idle | normal |

- Confirmed: The server was never overloaded (overall CPU never above about 8%).
- The process migrates between cores, so the core number is irrelevant; the **total of one core** is what matters.
- Unconfirmed: CPU totals suggest that **not every busy phase is caused by `q_main01`** (see 4.11 and 5.3).
- The small hourly bumps at `xx:10` (for example 03:10 with 3.6% iowait) look like scheduled jobs and are unrelated.

### 4.3 Identifying the session

Query: [A.1](#a1-map-os-pid-to-session).

| Field | Value |
|---|---|
| SID / SERIAL# | 100 / 13340 |
| OS process (SPID) | 2474 |
| User / program / module | `APP_A_LIVE` / `erp_app.exe` / `erp_app.exe` |
| Current `SQL_ID` | `q_main01` |
| Wait event | `asynch descriptor resize` (harmless internal async I/O housekeeping) |
| Status / last call | ACTIVE / 1,512 seconds |
| Logical reads | 776,044,104 |

Confirmed: The busy process is the Client A session. 776 million logical reads in about 25 minutes confirm the CPU is spent reading buffer cache blocks.

### 4.4 First hypothesis: literal SQL on `T_ORDLINE` (secondary issue)

The first SQL text found was `SELECT '<ROW_ID>' rid FROM T_ORDLINE WHERE ROW_ID = '<ROW_ID>' FOR UPDATE NOWAIT`. Its plan is an optimal `INDEX UNIQUE SCAN`, but it uses **literal values** instead of bind variables.

| Metric | Value |
|---|---|
| Distinct SQL variants (same `force_matching_signature`) | 7,211 (108,927 executions in total) |
| Parse count (total) | 76,387 |
| Parse count (hard) | 7,093 |
| Execute count | 210,968 |
| Session logical reads | 799,440,076 |
| Average logical reads per execution | about 3,790 |

> [!NOTE]
> Literal SQL is real and wasteful (shared pool pollution, thousands of hard parses), but 7 thousand hard parses cannot explain a full core for 25+ minutes. An average of 3,790 gets per execution (versus 3-5 for a unique-index lookup) showed that **other, heavier SQL** ran in the same session. This is classified as a **secondary issue** (Section 4.11).

### 4.5 The culprit: SQL `q_main01`

The statement is `SELECT ... FROM T_SCH S ... ORDER BY (SELECT COUNT(1) FROM T_SCHLINE, T_ORDLINE, T_ORDER ...)`. The bind names (`:B1` ... `:B104`) show it is **static SQL inside PL/SQL**, not text sent directly by `erp_app.exe`.

```mermaid
flowchart TB
    P["SQL q_main01<br/>static SQL in PL/SQL"]
    P --> C1["Child 1<br/>plan 3568681976<br/>created 12-08 07:28<br/>2,738 gets/exec"]
    P --> C4["Child 4<br/>plan 1760508024<br/>created 12-11 11:22<br/>3,087 gets/exec"]
    P --> C5["Child 5<br/>plan 1699937382<br/>created 12-14 10:02<br/>805,508 gets/exec"]
    classDef good fill:#d4edda,stroke:#28a745,color:#000
    classDef bad fill:#f8d7da,stroke:#dc3545,color:#000
    class C1,C4 good
    class C5 bad
```

*Figure 3 - Child cursors of SQL `q_main01`*

| Child | Plan hash | Created (`last_load_time`) | Executions | Gets / exec | Relative cost | Quality |
|---|---|---|---|---|---|---|
| 1 | 3568681976 | 2026-12-08 07:28:52 | 2,258 | 2,738 | `▏` | good |
| 4 | 1760508024 | 2026-12-11 11:22:20 | 602 | 3,087 | `▏` | good |
| **5** | **1699937382** | 2026-12-14 10:02:26 | 1,807 (latest) | **805,508** (latest) | `██████████████████████████████` | **bad** |

(One block is about 27,000 gets per execution.)

- Confirmed: Child 5 accounted for about 5,035 CPU seconds at the first reading and 5,653 s later; children 1 and 4 almost none.
- Confirmed: Children 4 and 5 share the same optimizer environment (`3836250743`); `IS_BIND_SENSITIVE = N` and `IS_BIND_AWARE = N`. The plan is fixed by the bind values peeked at hard parse and shared by every later execution.

### 4.6 Plan comparison: child 4 vs. child 5

Only the correlated scalar subquery `SELECT COUNT(1) FROM T_SCHLINE, T_ORDLINE, T_ORDER ...` differs.

```mermaid
flowchart LR
    subgraph Good["Child 4 - good plan"]
        G1["Index on T_ORDLINE<br/>date + category + status<br/>estimate 978 rows"] --> G2["Join T_ORDER"] --> G3["Join T_SCHLINE"]
    end
    subgraph Bad["Child 5 - bad plan"]
        B1["OR-expansion<br/>CONCATENATION"] --> B2["Branch 1: T_ORDER<br/>by CUST_CODE<br/>estimate 15 rows"]
        B2 --> B3["Probe T_ORDLINE per order<br/>date is only a filter"]
        B3 --> B4["Join T_SCHLINE"]
    end
```

*Figure 4 - Plan strategy: good plan vs. bad plan*

| Aspect | Child 4 (good) | Child 5 (bad) |
|---|---|---|
| Strategy | Starts from `T_ORDLINE` via `IDX_ORDLINE_01` (access on order date + category + status) | `CONCATENATION` (OR-expansion) of `L.ITEM_CODE = :B19 OR O.CUST_CODE = :B17` |
| First branch | One access path bounded by date | Starts from `T_ORDER` via `IDX_ORDER_02` on `CUST_CODE`, then `T_ORDLINE` via `PK_ORDLINE`; order date is only a **filter** |
| Cost depends on customer size? | No | **Yes** |
| Peeked customer bind | `CUST_M` | `CUST_S` |

### 4.7 Evidence that customer size drives the cost

Query: [A.8](#a8-customer-size-and-column-statistics).

| Customer | Orders in `T_ORDER` | Relative size |
|---|---|---|
| `CUST_S` (peeked when child 5 was created) | **53** | `▏` |
| Average customer | 45 | `▏` |
| `CUST_L` (bind captured in child 5 at run time) | **6,237** (the maximum of all customers) | `██████████████████████████████` |

- Strong inference: 765,603 gets / 6,237 orders ≈ **123 gets per order**, which is plausible for per-order probes into `T_ORDLINE`, `T_DETAIL` and `T_SCHLINE`.
- The plan was optimized for a 53-order customer and then reused for the largest customer.

### 4.8 Hypothesis rejected: stale statistics on the order date

| Item | Value |
|---|---|
| `T_ORDLINE.ORDER_DATE` `high_value` (raw) | `787E0C1F010101` → **2026-12-31** |
| `low_value` (raw) | `78760901010101` → 2018-09-01 |
| Bind dates seen | 2026-12-15 and 2026-12-26 |
| `T_ORDER.CUST_CODE` histogram | HEIGHT BALANCED, 718 distinct values, analyzed 2026-11-03 |

Rejected: The bind dates are inside the statistics range, so "out-of-range date" is **not** a cause.

### 4.9 Why a new child cursor is created: rolling invalidation

Query: [A.9](#a9-why-a-child-cursor-was-created).

```mermaid
sequenceDiagram
    participant J as Statistics job (10:00)
    participant SP as Shared pool
    participant G as ERP App session
    J->>SP: DBMS_STATS on dependent tables
    Note over SP: Cursor marked for rolling invalidation
    G->>SP: Next execution of the SQL
    SP-->>G: Hard parse using the first bind values (peeking)
    Note over SP: New child cursor, plan fixed (not bind aware)
    G->>SP: Later runs for other customers reuse the same plan
```

*Figure 5 - How a new plan is created (rolling invalidation)*

- Confirmed: `V$SQL_SHARED_CURSOR` shows `ROLL_INVALID_MISMATCH = Y` for **all three** children. Bind mismatch, bind length, optimizer mismatch, authorization mismatch and purged cursor are all `N`.
- A daily statistics job runs at **10:00** (for `T_SCH`: Dec 1, 3, 7, 10, 11; `T_SCHLINE`: Dec 8; `T_ORDLINE`: Dec 4).

| Child | Created | Related statistics event | Match |
|---|---|---|---|
| 1 | 2026-12-08 07:28:52 | `T_SCH` stats on 12-07 10:00 (first execution next morning) | Yes |
| 4 | 2026-12-11 11:22:20 | `T_SCH` stats on 12-11 10:00 | Yes |
| 5 | 2026-12-14 10:02:26 | No table of this SQL has statistics updates on or after 12-14 | Not explained |

### 4.10 Session lifecycle

| Time / event | Observation |
|---|---|
| About 11:01-11:03 | PID 2474 at 100% CPU (`top`) |
| About 11:26 | PID 2474 absent from `top`, server idle |
| Later | **Same** session (SID 100, serial# 13340, SPID 2474) ACTIVE again, current call about 298 s, child 5 +36 executions (about 1.2 million gets/exec) |
| After the purge | Session INACTIVE, event `SQL*Net message from client`, about 521 s; no new child cursor yet |

The workload is **phase-based**: busy phases alternate with idle phases. A `top` taken during an idle phase can wrongly suggest the problem is gone (see 5.4).

### 4.11 Other heavy SQL (secondary findings)

Figures are cumulative since each cursor was created; they do not describe current load.

| SQL ID | Description | Executions | Cumulative CPU | Gets / exec | Observation |
|---|---|---|---|---|---|
| `q_func01` | `FN_ORDER_CHECK` via `FROM dual` | 113,351 | 83,222 s | 30,728 | Largest cumulative CPU, few new executions recently |
| `q_conf01` | `SELECT CONFIG_PARAM FROM T_CONFIG WHERE CONFIG_CODE = :B1` | 1.5 billion | 15,272 s | about 0 | Measured on 2026-12-16: 730.6 executions per second, 0.2 gets and 0.01 ms per execution, about 0.7% of one core. Database cost is negligible; **not** a cause of the CPU problem. Only a possible client round-trip cost; caching in the application is optional (low priority) |
| `q_func02` | `FN_VERSION_CHECK` via `FROM dual` | 279,015 | 6,109 s | 401 | Per-row function pattern |
| `q_upd01` | `UPDATE T_MATRIX ... WHERE row_id = :16` | 28 | 5,750 s (about 205 s/exec) | **51.9 million** | Plan is optimal (`INDEX UNIQUE SCAN`); likely array/bulk DML or other work. Check `rows_processed` (A.12) |
| `q_inv01` | Inventory query, hint `USE_NL` | 860 | 4,144 s | 661,029 | Heavy; needs plan review |
| `q_ins01` | `INSERT INTO TMP_LOCK` | 31.2 million | 2,248 s | 4 | Row-by-row locking pattern |
| `q_cnt01`, `q_cnt02` | `COUNT` on `TMP_LOCK`; `T_CONFIG` lookup | 77.6 / 20.5 million | 1,349 / 1,560 s | 2-3 | Cacheable |
| `q_meta01` | Primary-key lookup via `ALL_CONSTRAINTS` | about 17,000 | n/a | 37,037 | Cache the result in the application |
| `T_ORDLINE` literal SQL | `FOR UPDATE NOWAIT` with literal row IDs | 108,927 | n/a | n/a | Use bind variables (7,211 variants) |

---

<a id="s5"></a>

## 5. Analysis

### 5.1 Root cause

```mermaid
flowchart TB
    A["Daily statistics job (10:00)<br/>DBMS_STATS on dependent tables"] --> B["Rolling invalidation<br/>of the cursor for q_main01"]
    B --> C["Next execution hard-parses<br/>with the FIRST bind values it sees"]
    C --> D["Plan fixed<br/>not bind sensitive, not bind aware"]
    D --> E{"Peeked customer small?"}
    E -- "yes, e.g. 53 orders" --> F["OR-expansion plan:<br/>start from T_ORDER by CUST_CODE"]
    E -- "other binds" --> G["Date-bounded plan<br/>about 3,000 gets per execution"]
    F --> H["ERP App later runs the same cursor<br/>for the largest customer, 6,237 orders"]
    H --> I["About 800,000 gets per execution<br/>1,000+ executions"]
    I --> J["One core at 100% for tens of minutes"]
    classDef bad fill:#f8d7da,stroke:#dc3545,color:#000
    classDef good fill:#d4edda,stroke:#28a745,color:#000
    class F,H,I,J bad
    class G good
```

*Figure 6 - Root cause chain*

### 5.2 Contributing factors

| # | Factor | Effect |
|---|---|---|
| 1 | Bind peeking with no adaptive cursor sharing | One plan serves customers of very different size |
| 2 | `OR` condition mixing `ITEM_CODE` and `CUST_CODE` | Allows the optimizer to choose OR-expansion |
| 3 | Daily statistics job at 10:00 | Triggers a new hard parse (a new "draw") |
| 4 | Highly skewed customer sizes (53 to 6,237 orders) | Same plan has a 100-fold different cost |
| 5 | Correlated scalar subquery in `ORDER BY` | The expensive `COUNT(1)` runs once per `T_SCH` row |
| 6 | No test environment, Standard Edition | Fewer safe tools to pin or rehearse a plan |

### 5.3 Confidence

| Statement | Confidence | Basis |
|---|---|---|
| Child 5's plan is about 260-290 times costlier than children 1 and 4 | Confirmed | `V$SQL` statistics |
| All children were created by rolling invalidation | Confirmed | `V$SQL_SHARED_CURSOR` |
| Child 5's plan was built from a small customer's bind and is shared for all customers | Strong inference | Peeked `CUST_S` (53 orders) vs. captured `CUST_L` (6,237 orders); about 123 gets per order |
| Child 4's cost is independent of customer size | Strong inference | Access path is date/category/status based; **not measured** with the largest customer |
| The 10:00 statistics job triggers new children | Partially confirmed | Matches children 1 and 4; **child 5 not explained** |
| The 06:00-07:15 busy phase was caused by `q_main01` | Unconfirmed | CPU totals suggest other SQL contributed |

### 5.4 Corrections to earlier hypotheses
| # | Earlier statement | Revised conclusion |
|---|---|---|
| 1 | The literal-SQL lookup on `T_ORDLINE` was the main CPU consumer | Real but **secondary**; the heavy SQL was `q_main01` |
| 2 | Out-of-range statistics on `ORDER_DATE` explain the bad estimate | **Rejected**: `high_value` is 2026-12-31 |
| 3 | The CPU drop at 11:26 meant session 100 finished by itself | **Wrong**: the same session was alive and became ACTIVE again |
| 4 | Use AWR/ASH, SQL Plan Baselines and `GATHER_TABLE_STATS` as the fix | AWR/ASH not licensed in Standard Edition, SPM probably unavailable, and gathering statistics does **not** fix the cause (it triggers new plan draws) |

### 5.5 Impact assessment

| Area | Rating | Evidence |
|---|---|---|
| Server capacity | Low | Overall CPU below about 8%, 14 cores |
| Memory / swap / I/O | Low | No swapping, iowait about 0.1-0.2% |
| Blocking / locks | Low | `blocking_session` query returned no rows |
| ERP App batch duration | Medium | Busy phases of about 75-90 minutes |
| Business impact | Unknown | To be confirmed with Client A in TKT-001 |
| Recurrence risk | High | The good plan is in use since the purge, but the permanent fix is pending; every statistics run is a new draw |

---

<a id="s6"></a>

## 6. Actions Taken

| # | Time (2026-12-16 unless dated) | Action | Result | Status |
|---|---|---|---|---|
| 1 | Investigation | Read-only queries on `V$SESSION`, `V$SQL`, `V$SQL_PLAN`, `V$SQL_SHARED_CURSOR`, `DBA_TAB_STATS_HISTORY`, `DBA_TAB_COL_STATISTICS`; analysis of `top` and `sar` | Root cause identified | Done |
| 2 | After session 100 was seen ACTIVE again | `EXEC DBMS_SHARED_POOL.PURGE('<address>,<hash_value>', 'C')` for `q_main01` (executed by the author) | Cursor removed; `V$SQL` returns no rows for the SQL ID | Done |
| 3 | Afterwards | `V$SESSION` check for SID 100 | INACTIVE, waiting for the client (about 521 s); no new child cursor yet | Waiting |
| 4 | Ongoing | Server monitored while waiting for ERP App to run again | - | Done (monitoring continues) |
| 5 | Later on 2026-12-16 | `V$SQL` for `q_main01` | One new child 0, plan hash `3568681976` (same as the earlier good child 1), 430 executions, **410 gets per execution**, 2 s CPU; operators report CPU peaks that rise and fall quickly, maximum 65% | Validated |
| 6 | Later on 2026-12-16 | User feedback | Users report it is "somewhat better than before" (not fully normal); the contingency plan in Section 7.4 applies to the remaining slowness | Partially improved |
| 7 | Later on 2026-12-16 | A.1 on the top process: SID 1180 running `q_conf01`; then `V$SQL` and a 60-second execution sample | Event `SQL*Net more data to client`; 0.2 gets and 0.01 ms per execution; 730.6 executions per second (about 0.7% of one core) | `T_CONFIG` excluded as a cause |
| 8 | 2026-12-17 from 08:00 | Server monitoring; `top` at 09:30 | No issue reported; load average 0.00-0.05, 99.7% idle | Normal |
| 9 | 2026-12-17 | `sar` for 05:00-09:30 | About 7% user CPU (one of 14 cores) from about 06:00 to 07:10, then idle; `q_main01` had not run since 16-12 18:44, so it is **not** the cause of this phase | Cause not yet identified |
| 10 | 2026-12-17 | `V$SQL` (SQL last active 06:00-07:30, over 60 s CPU) and `DBA_SCHEDULER_JOB_RUN_DETAILS` | No matching SQL; scheduler jobs in that window used under 1 s of CPU each. An OS process or cron job is not yet ruled out | Open |
| 11 | 2026-12-17 10:21 | `V$SQL` for `q_main01` | Child 0, plan hash `3568681976`, last active 10:20, 748 executions, 552 gets per execution; re-check in the afternoon because rolling invalidation can take several hours | Good |
| 12 | 2026-12-17 10:30 | Installed `/opt/dba/scripts/capture.sh` in the `oracle` crontab (every 5 minutes, 06:00-07:30) to catch the morning busy phase | Manual runs work and write to `/tmp/oracle_monitoring/`; the first scheduled run is expected on 2026-12-18 at 06:00 | Waiting for data |
| 13 | 2026-12-17 10:30-10:35 | Three test samples from the capture script | Server 99% idle; one short `erp_app.exe` activity (SID 202, SQL `q_job01`, 28.5% CPU, 23 s CPU time); nothing abnormal | Normal |

> [!NOTE]
> The purge is **validated** (step 5 above). One residual caveat: the sample contains 430 executions and may not yet include the largest customer (6,237 orders), so keep monitoring.

---

<a id="s7"></a>

## 7. Recommendations

### 7.1 Options

| ID | Option | Edition fit | Effect | Production risk |
|---|---|---|---|---|
| **A** | Add hint `NO_EXPAND` (or rewrite the `OR` condition) in the **PL/SQL source** containing the SQL | Standard Edition OK | Permanent; the plan no longer depends on re-parse | Medium: needs code change and controlled release |
| B | Purge the cursor again when a bad child appears (re-roll the plan) | OK | Stop-gap; outcome is random | Low (one hard parse of one SQL) |
| C | Lock statistics on `T_SCH`, `T_SCHLINE`, `T_ORDLINE` | OK | Prevents invalidation by the daily job | Medium: statistics go stale for other SQL; not before A |
| D | SQL Plan Baseline from child 4 (plan hash `1760508024`) | Probably not available | Would pin the good plan | Low, if available; verify `ORA-00439` first |
| E | Rewrite the correlated scalar subquery in `ORDER BY` as a join/aggregate | OK | Removes the per-row `COUNT(1)` pattern | Medium: requires change and testing |

### 7.2 Roadmap

```mermaid
flowchart LR
    S1["Now<br/>Monitor and re-purge if bad"] --> S2["Locate PL/SQL object<br/>A.11"]
    S2 --> S3["Prepare hint NO_EXPAND<br/>or rewrite"]
    S3 --> S4["Controlled release<br/>with owners approval"]
    S4 --> S5["Validate and close TKT-001"]
    S1 -. "optional" .-> S6["Check SPM availability"]
    S5 --> S7["Backlog:<br/>bind variables, caching, batch locking"]
```

*Figure 7 - Remediation roadmap*

Not recommended: changing `cursor_sharing`, hidden parameters, gathering statistics for the whole schema, or killing session 100 without approval of the ERP App owners (the transaction would be rolled back and could hold locks during rollback).

### 7.3 Production impact assessment

| Action | Impact on running transactions | Safe during business hours? |
|---|---|---|
| Read-only diagnostic queries | None | Yes |
| `DBMS_SHARED_POOL.PURGE` of one cursor | No transaction cancelled, no locks; next execution hard-parses once (milliseconds). Behavior on an in-use cursor may differ by patch level | Yes |
| Hint / PL/SQL change (option A) | None to data; requires a controlled release | After approval |
| `GATHER_TABLE_STATS` | I/O and CPU increase; may invalidate cursors and change plans of other SQL | No (maintenance window) |
| `ALTER SYSTEM KILL SESSION` | Transaction rolled back; locks held during rollback | No (without approval) |

Verified: no sessions were blocked.

### 7.4 Contingency action plan if the system is still slow

Use this plan when users still report slowness after the purge was validated (Section 6). Work from top to bottom: each priority is tried only if the previous one did not explain the slowness. All actions in P1-P4 are read-only or low risk and can be done during business hours.

| Priority | Trigger (what you observe) | Action | Reference | Production risk | Owner |
|---|---|---|---|---|---|
| High (P1) | `gets_per_exec` of `q_main01` is in the hundreds of thousands again (plan hash `1699937382`) | Purge the cursor again, wait 2-5 minutes, re-check the new child (Section 8.1) | A.14, A.5 | Low | DBA |
| High (P2) | One Oracle process at 100% of one core, but not `q_main01` | Map the PID to the session and SQL, then compare `gets_per_exec` and plan hash of that SQL with its earlier children | A.1, A.2, A.5, A.6 | None | DBA |
| High (P3) | Slowness lasts while CPU is low (users wait, `top` is quiet) | Check blocking sessions and the top wait events of the active sessions; do not kill anything without owner approval | A.13 | None | DBA |
| High (P4) | The same bad plan returns after the 10:00 statistics job | Prepare the permanent fix now: locate the PL/SQL object and add the `NO_EXPAND` hint or rewrite the `OR` condition; release under owner approval | A.11, option A | Low after approval | DBA + ERP App owners |
| Medium (P5) | The 06:00-07:15 busy phase still occurs and `q_main01` is not the cause | Check `rows_processed` of `q_upd01` (UPDATE of `T_MATRIX`, about 205 s CPU per execution) and review the plan of `q_inv01` (`USE_NL`, 661k gets per execution) | A.12, A.4 | None (read-only) | DBA |
| Medium (P6) | Many sessions, high parse CPU, no single heavy SQL | Review the literal `FOR UPDATE NOWAIT` variants on `T_ORDLINE` (7,211 variants) and the `TMP_LOCK` call volume; request bind variables in ERP App. `T_CONFIG` was measured and excluded (about 0.7% of one core) | A.3, Section 4.11 | None for analysis | ERP App owners |
| Low (P7) | Plan keeps changing for other SQL | Check SQL Plan Management availability (`ORA-00439` means the feature is not available on Standard Edition); otherwise rely on hints | Section 7.1 | None | DBA |
| Avoid | Any of: `cursor_sharing` change, hidden parameters, schema-wide `GATHER_TABLE_STATS`, killing session 100 | Do not do these without a maintenance window and explicit owner approval | Section 7.3 | High | - |

**Escalation rule:** if P1-P4 are exhausted and users still wait more than 30 minutes for the same screen or batch, record the exact user action, the time, and the session SID, then open a follow-up under TKT-001 with the output of A.1, A.2 and A.5 attached.

---

<a id="s8"></a>

## 8. Validation and Monitoring

### 8.1 Success criteria and decision flow

```mermaid
flowchart TD
    A["ERP App runs the SQL again<br/>(CPU rises in top, session ACTIVE)"] --> B["Wait 2-5 minutes<br/>query V$SQL for q_main01"]
    B --> C{"gets_per_exec of the new child"}
    C -- "about 2,000-5,000" --> D["Good plan<br/>keep monitoring"]
    C -- "hundreds of thousands" --> E["Bad plan again<br/>purge again, recheck in 2 min"]
    E --> B
    D --> F["Proceed with permanent fix A"]
    classDef good fill:#d4edda,stroke:#28a745,color:#000
    classDef bad fill:#f8d7da,stroke:#dc3545,color:#000
    class D,F good
    class E bad
```

*Figure 8 - Validation decision flow*

| Result | Meaning | Action |
|---|---|---|
| New child with about 2,000-5,000 gets per execution | Good plan | No action; keep monitoring |
| New child with hundreds of thousands | Bad plan again | Purge again (option B), recheck after 2 minutes |

### 8.2 Monitoring loop (runs until Ctrl+C)

```bash
while true; do
  sqlplus -s / as sysdba <<'EOF'
set pagesize 100 linesize 200 feedback off
SELECT TO_CHAR(SYSDATE,'HH24:MI:SS') ts, child_number, plan_hash_value, executions,
       ROUND(buffer_gets/NULLIF(executions,0)) gets_per_exec
FROM   v$sql WHERE sql_id = 'q_main01' ORDER BY child_number;
EOF
  sleep 60
done
```

### 8.3 Rollback

The purge is not reversible, but it is harmless: Oracle simply re-parses. If a bad plan returns, the system is no worse than before the purge.

---

<a id="s9"></a>

## 9. Open Items

| # | Item | Owner | Priority | Status |
|---|---|---|---|---|
| 1 | Validate the purge: capture the new child's `gets_per_exec` when ERP App runs again | DBA / author | High | Done (validated) |
| 2 | Locate the PL/SQL object containing `q_main01` (A.11); prepare the `NO_EXPAND` hint | DBA + ERP App owners | High | Pending |
| 3 | Explain why child 5 was created on 2026-12-14 10:02 | DBA | Medium | Open |
| 4 | Identify the SQL behind the 06:00-07:15 busy phase using ERP App job logs and `V$SQL` | DBA + ERP App owners | Medium | Open |
| 5 | Check `rows_processed` of `q_upd01`; analyze `q_inv01` | DBA | Medium | Open |
| 6 | Verify whether SQL Plan Management is available on this instance | DBA | Low | Open |
| 7 | Check for recurrence on other days (`sar` files) | Author | Low | Open |
| 8 | Application-level improvements (bind variables, caching, batch locking) | ERP App owners | Low | Backlog |
| 9 | Record reporter, time reported, customer complaint and business impact from TKT-001 in Section 2.2 | Author | Medium | Pending |
| 10 | Assign reviewer and approver (Document Control) | Author | Low | Pending |
| 11 | Identify what uses one core from 06:00 to 07:10 (`/etc/cron.d`, root crontab, `DBA_JOBS`, capture log of A.15); the `oracle` crontab had no other job | DBA | Medium | Capture scheduled; data due 2026-12-18 |

---

<a id="s10"></a>

## 10. Conclusion

- Confirmed: The 100% CPU is a single core consumed by one SQL statement (`q_main01`) running with a degraded plan; the server itself has ample capacity.
- Strong inference: The plan is created by chance at each re-parse and then shared by all customers; the largest customer (6,237 orders) pays about 260-290 times the normal cost.
- A stop-gap purge was applied and validated: the new child cursor used the good plan (410 gets per execution) and was still using it on 2026-12-17 at 10:21 (552 gets per execution).
- The permanent fix is a hint or rewrite in the PL/SQL source; the object must be located first.
- Several other heavy SQL statements and application patterns (literal SQL, repeated configuration lookups, row-by-row locking) are recorded for follow-up.

---

<a id="appendix-a"></a>

## Appendix A - Query Reference

### A.1 Map OS PID to session

```sql
SELECT s.sid, s.serial#, s.username, s.status, s.program, s.module,
       s.sql_id, s.event, s.last_call_et AS seconds_running,
       i.block_gets + i.consistent_gets AS logical_reads
FROM   v$process p
JOIN   v$session s ON s.paddr = p.addr
JOIN   v$sess_io i ON i.sid = s.sid
WHERE  p.spid = 2474;
```

### A.2 SQL text and plan by SQL ID

```sql
SELECT sql_text FROM v$sql WHERE sql_id = '<sql_id>';
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR('<sql_id>', NULL, 'TYPICAL +PEEKED_BINDS'));
```

### A.3 Literal SQL detection and session parse statistics

```sql
SELECT force_matching_signature, COUNT(*) variants, SUM(executions) execs
FROM   v$sql
WHERE  sql_text LIKE 'SELECT ''%'' rid  FROM T_ORDLINE%'
GROUP  BY force_matching_signature ORDER BY 2 DESC;

SELECT n.name, s.value
FROM   v$sesstat s JOIN v$statname n ON n.statistic# = s.statistic#
WHERE  s.sid = 100 AND n.name IN
       ('parse count (total)','parse count (hard)','execute count','session logical reads');
```

### A.4 Heaviest SQL of the application schema

```sql
SELECT * FROM (
  SELECT sql_id, child_number, plan_hash_value, executions,
         ROUND(cpu_time/1e6) cpu_s,
         ROUND(buffer_gets/NULLIF(executions,0)) gets_per_exec,
         last_active_time, SUBSTR(sql_text,1,60) sql_text
  FROM   v$sql
  WHERE  parsing_schema_name = 'APP_A_LIVE' AND last_active_time >= TRUNC(SYSDATE)
  ORDER  BY cpu_time DESC)
WHERE ROWNUM <= 10;
```

### A.5 Child cursors of the problem SQL

```sql
SELECT child_number, plan_hash_value, executions,
       ROUND(buffer_gets/NULLIF(executions,0)) gets_per_exec,
       optimizer_env_hash_value, is_bind_sensitive, is_bind_aware,
       first_load_time, last_load_time, last_active_time
FROM   v$sql WHERE sql_id = 'q_main01' ORDER BY child_number;
```

### A.6 Compare plans and peeked binds

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR('q_main01', 4, 'TYPICAL +PEEKED_BINDS'));
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR('q_main01', 5, 'TYPICAL +PEEKED_BINDS'));

SELECT child_number, name, position, datatype_string, value_string, last_captured
FROM   v$sql_bind_capture
WHERE  sql_id = 'q_main01' AND child_number IN (4,5)
ORDER  BY child_number, position;
```

### A.7 Table statistics

```sql
SELECT table_name, num_rows, last_analyzed, stale_stats
FROM   dba_tab_statistics
WHERE  owner = 'APP_A_LIVE'
AND    table_name IN ('T_SCH','T_SCHLINE','T_ORDLINE','T_ORDER','TMP_KEYS');
```

### A.8 Customer size and column statistics

```sql
SELECT cust_code, COUNT(*) cnt
FROM   APP_A_LIVE.T_ORDER
WHERE  cust_code IN ('CUST_L','CUST_S') GROUP BY cust_code;

SELECT MIN(cnt) min_cnt, ROUND(AVG(cnt)) avg_cnt, MAX(cnt) max_cnt
FROM  (SELECT COUNT(*) cnt FROM APP_A_LIVE.T_ORDER GROUP BY cust_code);

SELECT column_name, num_distinct, histogram, last_analyzed, high_value, low_value
FROM   dba_tab_col_statistics
WHERE  owner = 'APP_A_LIVE'
AND   ((table_name = 'T_ORDLINE' AND column_name = 'ORDER_DATE')
    OR (table_name = 'T_ORDER'  AND column_name = 'CUST_CODE'));
```

Decoding a DATE `high_value` (RAW): bytes are century+100, year+100, month, day, hour+1, minute+1, second+1. Example: `78 7E 0C 1F` = (0x78-100=20)(0x7E-100=26) = 2026, month 12, day 31.

### A.9 Why a child cursor was created

```sql
SELECT child_number, roll_invalid_mismatch, bind_mismatch, bind_length_upgradeable,
       optimizer_mismatch, auth_check_mismatch, stats_row_mismatch, purged_cursor
FROM   v$sql_shared_cursor WHERE sql_id = 'q_main01';

SELECT table_name, stats_update_time
FROM   dba_tab_stats_history
WHERE  stats_update_time >= DATE '2026-12-01' ORDER BY stats_update_time;

SELECT h.table_name, h.stats_update_time
FROM   dba_tab_stats_history h
WHERE  h.owner = 'APP_A_LIVE' AND h.stats_update_time >= DATE '2026-12-14'
AND    h.table_name IN (SELECT d.to_name FROM v$object_dependency d, v$sqlarea a
                        WHERE d.from_address = a.address AND d.from_hash = a.hash_value
                        AND a.sql_id = 'q_main01');
```

### A.10 OS CPU history

```bash
ls -l /var/log/sa/sa[0-9][0-9]
sar -u -f /var/log/sa/sa16
sar -P ALL -f /var/log/sa/sa16
for f in /var/log/sa/sa[0-9][0-9]; do echo "== $f"; LC_ALL=C sar -u -f $f | awk '$3=="all" && $4+0>5'; done
```

### A.11 Locate the PL/SQL source of the SQL

```sql
SELECT s.program_id, s.program_line#, o.owner, o.object_name, o.object_type
FROM   v$sql s JOIN dba_objects o ON o.object_id = s.program_id
WHERE  s.sql_id = 'q_main01' AND s.program_id > 0;

SELECT owner, name, type, line, text FROM dba_source
WHERE  UPPER(text) LIKE '%TMP_ITEM_COUNT%' OR UPPER(text) LIKE '%TMP_KEYS%';
```

Note: the first query depends on the cursor being present in `v$sql`; after a purge it returns rows only after the SQL runs again.

### A.12 Row counts for the heavy UPDATE

```sql
SELECT executions, rows_processed,
       ROUND(rows_processed/NULLIF(executions,0)) rows_per_exec,
       ROUND(buffer_gets/NULLIF(rows_processed,0),1) gets_per_row
FROM   v$sql WHERE sql_id = 'q_upd01';
```

### A.13 Blocking check

```sql
SELECT sid, serial#, username, blocking_session, event, seconds_in_wait
FROM   v$session WHERE blocking_session IS NOT NULL;
```

### A.14 Purge a single cursor (stop-gap, option B)

```sql
SELECT address, hash_value FROM v$sqlarea WHERE sql_id = 'q_main01';
EXEC DBMS_SHARED_POOL.PURGE('<address>,<hash_value>', 'C');
```

Do not use `ALTER SYSTEM FLUSH SHARED_POOL`: it affects every SQL in the instance.

### A.15 Scheduled capture of server activity

Read-only capture of the top processes and the active user sessions. It is temporary: remove the two crontab lines once the cause of the morning phase is known. Copy the log after each run, because `/tmp` can be cleared. The `mkdir -p` line was added to this listing on 2026-12-17; add it to the installed script on the server as well.

```bash
#!/bin/bash
. /home/oracle/.bash_profile
mkdir -p /tmp/oracle_monitoring
{
echo "=== $(date '+%F %T') ==="
top -b -n 1 -c | head -22
sqlplus -s "/ as sysdba" <<'EOF'
set linesize 200 pagesize 100
select p.spid, s.sid, s.username, s.program, s.machine, s.sql_id, s.event, s.last_call_et
from v$session s join v$process p on p.addr = s.paddr
where s.status = 'ACTIVE' and s.type = 'USER';
EOF
} >> /tmp/oracle_monitoring/oracle_capture_$(date +%F).log 2>&1
```

Crontab entries of user `oracle`:

```bash
*/5 6 * * * /opt/dba/scripts/capture.sh > /dev/null 2>&1
0-30/5 7 * * * /opt/dba/scripts/capture.sh > /dev/null 2>&1
```

---

<a id="appendix-b"></a>

## Appendix B - Key Data Tables

### B.1 `q_main01` child cursor history

| Child | Plan hash | Created (`last_load_time`) | Executions | Gets / exec | Quality |
|---|---|---|---|---|---|
| 1 | 3568681976 | 2026-12-08 07:28:52 | 2,258 | 2,738 | good |
| 4 | 1760508024 | 2026-12-11 11:22:20 | 602 | 3,087 | good |
| 5 | 1699937382 | 2026-12-14 10:02:26 | 1,807 (latest) | 805,508 (latest) | bad |

### B.2 Growth of child 5 during the investigation

| Observation | Executions | Gets / exec |
|---|---|---|
| First reading | 1,717 | 753,109 |
| Plan comparison | 1,727 | 765,603 |
| Later | 1,765 | 797,032 |
| Later | 1,771 | 797,992 |
| Latest before purge | 1,807 | 805,508 |

### B.3 Table statistics (as of the investigation)

| Table | Rows | Last analyzed |
|---|---|---|
| `T_SCH` | 977,790 | 2026-12-11 |
| `T_SCHLINE` | 4,177,989 | 2026-12-08 |
| `T_ORDLINE` | 3,782,802 | 2026-12-04 |
| `T_ORDER` | 32,502 | 2026-11-03 |
| `TMP_KEYS` | 0 | 2025-12-12 (stale, but the table is presumably populated at run time) |

---

<a id="appendix-c"></a>

## Appendix C - Glossary

| Term | Meaning |
|---|---|
| Child cursor | One executable version (with its own plan) of a parent SQL statement in the shared pool |
| Bind peeking | The optimizer inspects the first bind values at hard-parse time to build the plan |
| Rolling invalidation | After `DBMS_STATS` with auto-invalidate, dependent cursors are invalidated gradually (within hours) and re-parsed at the next execution |
| Hard / soft parse | Hard: build a new plan; soft: reuse an existing cursor |
| OR-expansion (`CONCATENATION`) | The optimizer splits an `OR` condition into separate branches (UNION ALL style) |
| Logical read / buffer get | Reading a block from the buffer cache; the main driver of CPU-bound SQL |
| SPM | SQL Plan Management (SQL Plan Baselines) |
| ASH / AWR | Active Session History / Automatic Workload Repository (Diagnostics Pack, not in Standard Edition) |
| `sar` | System Activity Reporter from `sysstat`; historical OS statistics |

---

<a id="s11"></a>

## 11. References

### 11.1 Oracle documentation (Oracle Database 11g Release 2, 11.2)

| # | Document | Used for |
|---|---|---|
| [1] | *Oracle Database Performance Tuning Guide*, 11g Release 2 (11.2) | Bind variable peeking, cursor sharing, adaptive cursor sharing, SQL plan management concepts |
| [2] | *Oracle Database PL/SQL Packages and Types Reference*, 11g Release 2 (11.2): `DBMS_XPLAN`, `DBMS_STATS` (`NO_INVALIDATE`, auto-invalidate), `DBMS_SPM`, `DBMS_SHARED_POOL` | Displaying plans, statistics gathering and rolling invalidation, baselines, purging a cursor |
| [3] | *Oracle Database Reference*, 11g Release 2 (11.2): `V$SQL`, `V$SQLAREA`, `V$SQL_SHARED_CURSOR`, `V$SQL_BIND_CAPTURE`, `V$SQL_PLAN`, `V$SESSION`, `V$PROCESS`, `V$SESS_IO`, `V$SESSTAT`, `V$OBJECT_DEPENDENCY`, `DBA_TAB_STATISTICS`, `DBA_TAB_COL_STATISTICS`, `DBA_TAB_STATS_HISTORY`, `DBA_SOURCE`, `DBA_OBJECTS` | Meaning of the columns used in the diagnostic queries (Appendix A) |
| [4] | *Oracle Database Licensing Information*, 11g Release 2 (11.2): database editions, options and management packs | Features unavailable or restricted in Standard Edition (Diagnostics Pack, Tuning Pack, SQL Plan Management) |
| [5] | *Oracle Database Concepts*, 11g Release 2 (11.2): shared SQL areas, parsing, cursors | Hard vs. soft parse, child cursors |
| [6] | *Oracle Database SQL Language Reference*, 11g Release 2 (11.2): optimizer hints (`NO_EXPAND`, `USE_NL`), `FOR UPDATE NOWAIT` | Hints proposed in the recommendations |

> [!NOTE]
> The behavior of `DBMS_SHARED_POOL.PURGE` on cursors that are currently in use, and the exact feature set of SQL Plan Management in Standard Edition, depend on the installed patch set. Confirm them against the official documentation for the actual patch level before relying on them.

### 11.2 Operating system documentation

| # | Document | Used for |
|---|---|---|
| [7] | `top(1)` manual page (procps) | Per-process and per-core CPU, load average, memory |
| [8] | `sar(1)` manual page (sysstat); history files in `/var/log/sa/` | Historical CPU utilization per core and per 10-minute interval |

### 11.3 Data sources from this investigation

All data were collected on 2026-12-16 and 2026-12-17 from the production server `dbserver01`.

| # | Source | Content | Section |
|---|---|---|---|
| [9] | `top` snapshots at about 11:01, 11:03 and 11:26 | Process 2474 at 100% CPU; per-core view; CPU back to idle | 4.1 |
| [10] | `sar -u` and `sar -P ALL` from `/var/log/sa/sa16` | CPU history of the day; busy phases about 06:00-07:15 and 09:50-11:20 | 4.2 |
| [11] | `V$PROCESS` / `V$SESSION` / `V$SESS_IO` | Mapping PID 2474 to SID 100, serial# 13340 | 4.3 |
| [12] | `V$SQL`, `V$SQLAREA` | SQL text, executions, CPU, gets per execution, child cursors | 4.4, 4.5, 4.11 |
| [13] | `DBMS_XPLAN.DISPLAY_CURSOR` for child 4 and child 5 | Plan comparison and peeked binds | 4.6 |
| [14] | `V$SQL_BIND_CAPTURE` | Bind values captured at run time (customer `CUST_L`) | 4.7 |
| [15] | `T_ORDER` row counts per customer; `DBA_TAB_COL_STATISTICS` | Customer sizes (53 vs. 6,237 orders); `high_value` of `ORDER_DATE` | 4.7, 4.8 |
| [16] | `V$SQL_SHARED_CURSOR` | `ROLL_INVALID_MISMATCH = Y` for all children | 4.9 |
| [17] | `DBA_TAB_STATS_HISTORY` | Daily 10:00 statistics job and its dates | 4.9 |
| [18] | `V$SESSION` after the purge | Session 100 INACTIVE, waiting for the customer | 4.10, 6 |
| [19] | Internal ticket **TKT-001** | Reported problem and customer complaint (details to be added) | 2.2 |

### 11.4 Internal cross-references

- Query scripts: Appendix A (A.1-A.15).
- Key data tables: Appendix B (B.1-B.3).
- Glossary: Appendix C.
- Document metadata, review and revision history: Document Control (top of this document).

---

<div align="center">

*End of document · Client A Oracle Performance Tuning Report · v1.0 · Kusnandar Rohim · 2026-12-17*

</div>
