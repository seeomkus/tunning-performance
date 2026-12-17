![Poster: Oracle Database performance tuning for Client A, single-core CPU saturation caused by a degraded SQL execution plan](client_a_oracle_performance_tuning_2026_12_16_poster.png)

# Oracle Database Performance Tuning - Client A

A root-cause analysis of one Oracle server process that kept a CPU core at 100% for tens of minutes, caused by a degraded SQL execution plan.

> All names that could identify the organization (application, server, schema, database objects, SQL IDs, customer codes, ticket and paths) are replaced with placeholders. The measurements come from the investigation.

## Summary

| Item | Detail |
|---|---|
| System | Oracle Database 11g Standard Edition on Oracle Linux 6, 14 CPUs |
| Application | ERP Application (ERP App) |
| Symptom | One server process at 100% of one core, in busy phases of about 75-90 minutes |
| Root cause | The plan was built from the bind values of a small customer (53 orders) and reused for the largest one (6,237 orders) |
| Cost | About 805,000 logical reads per execution, against 2,700-3,100 for the good plans |
| Stop-gap | Purge the single cursor with `DBMS_SHARED_POOL.PURGE`; validated at 410 logical reads per execution |
| Status | **Partially resolved**: the permanent fix is still pending |

## Final result

**Partially resolved** (as of 17 December 2026).

| Measure | Before | After the purge |
|---|---|---|
| Logical reads per execution | About 805,000 | 410 (552 on 17 December) |
| CPU | One core at 100% for 75-90 minutes | Short peaks, maximum 65% |
| User feedback | Slow | "Somewhat better than before", not fully normal |

The later figures may not yet include the largest customer, and the permanent fix is still pending, so the bad plan can return.

## How the problem happens

```mermaid
flowchart LR
    A["Daily statistics job"] --> B["Rolling invalidation<br/>of the cursor"]
    B --> C["Hard parse with the<br/>first bind values seen"]
    C --> D["Plan suited to a<br/>small customer"]
    D --> E["Reused for the<br/>largest customer"]
    E --> F["One CPU core<br/>at 100%"]
```

## Documents

Both files contain the same report in different formats.

| File name | Description |
|---|---|
| [CLIENT_A_Oracle_Performance_Tuning_2026-12-16.md](CLIENT_A_Oracle_Performance_Tuning_2026-12-16.md) | The full performance tuning and root-cause analysis report in Markdown format. Read it directly on GitHub; diagrams are rendered from Mermaid |
| [CLIENT_A_Oracle_Performance_Tuning_2026-12-16.html](CLIENT_A_Oracle_Performance_Tuning_2026-12-16.html) | The same report in HTML format, for reading in a web browser with a sidebar and search. Download the file and open it, because GitHub shows only its source |

## What is in the report

- Investigation method: from `top` and `sar` to the database session, the SQL statement and its execution plans
- Evidence for the root cause, confidence levels and corrected hypotheses
- Remediation options for Standard Edition (no AWR or ASH) and their production risk
- Contingency action plan with priorities, validation steps and open items
- Diagnostic queries and a scheduled capture script (Appendix A)

## Still open

- Add the `NO_EXPAND` hint, or rewrite the `OR` condition, in the PL/SQL source that contains the SQL
- Identify what uses one CPU core from about 06:00 to 07:10
- Review the other heavy SQL statements listed in Section 4.11

## Before reusing the queries or scripts

Object names, SQL IDs and paths are placeholders, so replace them with your own. Test any change against your Oracle version, edition and license before running it in production.

## Author

Kusnandar Rohim · Report version 1.0 · Data collected 16-17 December 2026
