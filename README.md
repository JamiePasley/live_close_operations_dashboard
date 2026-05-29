# Live Close Operations Dashboard

## Overview

This project simulates a live month-end close management process using Excel and Power BI. The system was designed to demonstrate operational accounting workflow tracking, close management reporting, and real-time visibility into blocked and overdue tasks during the financial close process.

The solution combines:

* A structured Excel-based close tracker for operational task management
* A Power BI dashboard for live close monitoring and reporting

The dashboard is designed to simulate how an accounting team or finance manager could monitor close progress throughout the month-end process.

---

## Tools Used

* Power BI
* Microsoft Excel
* DAX
* Power Query

---

## Key Features

### Excel Operational Tracker

The Excel source file functions as a lightweight operational workflow system and includes:

* Standardized month-end close task templates
* Dropdown-controlled status tracking
* Task ownership assignment
* Blocked task escalation tracking
* Overdue task logic
* Historical close archive structure
* Conditional formatting for operational visibility

### Power BI Dashboard

The Power BI dashboard provides:

* Current close status KPIs
* Completion percentage tracking
* Open and blocked task monitoring
* Task status distribution
* Active task ownership queues
* Critical task escalation visibility
* Interactive filtering and drill behavior

---

## Dashboard Focus

Unlike traditional executive finance dashboards focused primarily on historical KPI reporting, this dashboard was designed to function as a live operational management tool during close.

The dashboard answers questions such as:

* Which tasks are currently blocked?
* Which tasks are overdue?
* Who owns remaining open tasks?
* What areas of the close process are slowing down?
* How far along is the current close cycle?

---

## Workflow Design

The operational workflow follows this structure:

Excel Tracker → Power BI Desktop → Power BI Service Dashboard

Accounting team members update the Excel tracker throughout close, and the dashboard refreshes to provide near real-time operational visibility.

---

## Files Included

* `live_close_operations_dashboard.pbix`
* `close_tracker_source.xlsx`
* Dashboard screenshots

---

## Skills Demonstrated

* Financial close process design
* Operational reporting
* Workflow tracking
* Power BI dashboard development
* DAX calculations and measures
* Excel data governance and validation
* KPI development
* Conditional formatting and escalation logic
* Interactive dashboard design
