<div align="center">

# 🎄 Seasonal Production Planner

**A 10-step holiday-season planning engine built natively in NetSuite**

<img src="https://img.shields.io/badge/NetSuite-SuiteScript%202.1-0F4C81?style=flat-square"/>
<img src="https://img.shields.io/badge/Suitelets-0F4C81?style=flat-square"/>
<img src="https://img.shields.io/badge/Map%2FReduce-0F4C81?style=flat-square"/>
<img src="https://img.shields.io/badge/SuiteQL-0F4C81?style=flat-square"/>

</div>

## Overview

Seasonal peaks such as Thanksgiving and Christmas compress weeks of demand into a few production days. Before this system, planners worked across disconnected spreadsheets to translate customer prebooks into production plans, which made it hard to see capacity gaps, material shortages or schedule risk in time.

The Seasonal Production Planner replaces that process with a guided, 10-step workflow inside NetSuite. Each step has its own workspace, a live progress indicator and a clear hand-off to the next step, so the planning team always knows where the season stands.

## The 10-Step Workflow

```mermaid
flowchart LR
  H([Season Home]) --> S1[1. Item Grouping]
  S1 --> S2[2. Summary]
  S2 --> S3[3. Group Capacity]
  S3 --> S4[4. Pre-Planning]
  S4 --> S5[5. Table Plan]
  S5 --> S6[6. Procurement]
  S6 --> S7[7. Calendar]
  S7 --> S8[8. Room Close and Tracking]
  S8 --> S9[9. Department Schedule]
  S9 --> S10[10. STAR Report]
```

| Step | Purpose |
|---|---|
| **Season Home** | Season overview with status and progress for every step |
| **1. Item Grouping** | Group seasonal items and route each group for review and approval |
| **2. Summary** | Roll approved groups into daily labor hours and line totals |
| **3. Group Capacity** | Plan capacity by order and for unassigned demand, then lock each group |
| **4. Pre-Planning** | Select the demand lines that are ready to schedule |
| **5. Table Plan** | Assign work to production tables by day |
| **6. Procurement** | Turn the table plan into material requirements |
| **7. Calendar** | Day-by-day production plan for the whole season |
| **8. Room Close and Tracking** | End-of-day close that captures actual output against plan |
| **9. Department Schedule** | Department-level reference schedule for the floor |
| **10. STAR Report** | Season performance report across all closed production days |

## Key Capabilities

- **Guided workflow:** each step unlocks the next, with live progress so nothing is skipped
- **Plan vs. actual:** end-of-day room close feeds actual output back into the plan
- **Governance-safe processing:** heavy calculations run in the browser or in Map/Reduce to stay within NetSuite governance limits
- **Approval gates:** item groups and capacity plans are reviewed and locked before scheduling begins
- **Reporting:** season-level performance reporting for planning and leadership

## Architecture

- **Suitelets** for each step's workspace, with a shared season context
- **Client scripts** for real-time calculations and validation
- **Map/Reduce and scheduled scripts** for bulk processing and season roll-over
- **Custom records** for season, group, capacity, table plan and daily close data
- **SuiteQL** for fast reporting across prebooks, sales orders and inventory

## Note

This repository is a portfolio write-up. The production code and data belong to a private NetSuite account and are not published. Any sample data shown here is synthetic.
