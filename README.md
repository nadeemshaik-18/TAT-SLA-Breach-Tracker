# 📋 TAT & SLA Breach Tracker — E-Commerce Operations

> An Excel-based operational tracker to monitor Turnaround Time (TAT) and flag SLA breaches across customer tickets in e-commerce operations.

---

## 🔍 Problem Statement

In e-commerce operations, customer tickets — refund requests, return requests, and delivery complaints — must be resolved within defined SLA timelines. Without a structured tracking system, ops teams struggle to:

- Identify which tickets are taking too long to close
- Measure how often SLA deadlines are being missed
- Report breach trends to management on a weekly basis
- Hold agents accountable for resolution performance

This tracker was built to solve exactly that — a single Excel file that logs tickets, auto-calculates TAT, flags SLA breaches, and generates a ready-to-share MIS report every week.

---

## 📁 Files in This Repository

| File | Description |
|------|-------------|
| `TAT_SLA_Breach_Tracker.xlsx` | Main operational tracker with 5 sheets — Ticket Log, SLA Summary, Agent Performance, Weekly MIS Report, and How To Use |
| `SOP_TAT_SLA_Breach_Tracker.docx` | Standard Operating Procedure document defining the end-to-end process, escalation matrix, and key terms |
| `README.md` | Project overview (this file) |

---

## 🗂️ What's Inside the Excel Tracker

### Sheet 1 — Ticket Log
Raw data entry sheet. Logs 100 mock customer tickets across 3 categories with the following fields:

- Ticket ID, Date Raised, Date Closed
- Category, Sub-Category, Region, Assigned Agent, Priority, Status
- **TAT (Days)** — auto-calculated from Date Raised to Date Closed
- **SLA Breach flag** — auto-flagged YES / NO based on SLA limit per category

### Sheet 2 — SLA Summary
Auto-updating breach analysis broken down by:
- Ticket Category (Refund, Return, Delivery Complaint)
- Region (North, South, East, West, Central)

Metrics: Total tickets, closed tickets, breached tickets, breach %, average TAT

### Sheet 3 — Agent Performance
Agent-wise performance report showing:
- Tickets assigned, closed, and open per agent
- Individual breach % and average TAT
- Helps identify top and bottom performers

### Sheet 4 — Weekly MIS Report
KPI snapshot designed to be shared with the Operations Manager every Monday:
- Total tickets, closed, open, breached
- Overall breach % vs benchmark
- Average TAT vs target
- Color-coded status — 🟢 On Track / 🔴 Action Needed

### Sheet 5 — How To Use
Instructions sheet explaining each tab and important notes for data entry.

---

## 📊 SLA Limits by Ticket Category

| Ticket Category | SLA Limit | Responsible Team |
|----------------|-----------|-----------------|
| Refund Request | 5 Business Days | Finance Ops / Customer Support |
| Return Request | 4 Business Days | Warehouse Ops / Logistics |
| Delivery Complaint | 3 Business Days | Last-Mile / Delivery Ops |

---

## 📈 Sample Insights from the Data

- Overall SLA breach rate across 100 tickets: **~28%**
- Delivery Complaints had the highest breach rate due to the tightest SLA (3 days)
- The **East region** recorded the highest number of High Priority breaches
- Average TAT for Refund Requests: **~4.2 days** — within SLA but close to the limit
- **~20% of tickets** remained open at the end of the reporting period, flagged for follow-up

---

## ⚙️ How It Works

```
Customer raises ticket
        ↓
Ticket logged in Sheet 1 (Ticket Log)
        ↓
Agent resolves → Date Closed updated → Status changed to Closed
        ↓
TAT auto-calculates (Date Closed - Date Raised)
        ↓
SLA Breach auto-flags YES if TAT > SLA Limit
        ↓
SLA Summary + Agent Performance sheets update automatically
        ↓
Weekly MIS Report reviewed every Monday → shared with manager
        ↓
Breach % > 25% or High Priority breach → Escalation triggered
```

---

## 🛠️ Tools Used

- **Microsoft Excel** — data entry, formula-driven TAT calculation, SLA breach flagging, conditional formatting, pivot-style summaries
- **Microsoft Word** — SOP documentation

---

## 📄 SOP Highlights

The SOP document covers:
- Purpose and scope of the tracker
- Key terms — TAT, SLA, Breach %, MIS Report
- Step-by-step process from ticket receipt to weekly reporting
- Escalation matrix — when to escalate, to whom, and within what timeline
- Document control and version history

---

## 🚀 How to Use This Tracker

1. Download `TAT_SLA_Breach_Tracker.xlsx`
2. Open the **Ticket Log** sheet
3. Add new tickets in rows below row 2 — fill columns A to I
4. Once a ticket is resolved, update **Date Closed** (column C) and change **Status** to `Closed`
5. TAT (column J) and SLA Breach (column L) calculate automatically
6. Check **SLA Summary** and **Weekly MIS Report** — they update instantly
7. Share the Weekly MIS Report sheet with your manager every Monday

> ⚠️ Do not change the column order in the Ticket Log — all formulas depend on fixed column positions.

---

## 👤 About This Project

This project was built to demonstrate operational thinking and Excel-based MIS skills relevant to roles in:

- Operations Executive / Operations Analyst
- MIS Executive / Reporting Executive
- Process Executive / Business Operations Associate
- Workforce Analyst / Customer Operations Executive

---
