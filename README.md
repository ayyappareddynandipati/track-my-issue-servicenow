# Track My Issue: University IT Issue Tracking on ServiceNow

ServiceNow ITSM project that simulates a campus IT helpdesk, where students and staff report IT issues and the IT team tracks them from incident to resolution.

**Full project report:** [TrackMyIssue.pdf](TrackMyIssue.pdf)

![Visual Task Board tracking college IT issues across To Do, Doing and Done](docs/screenshots/visual-task-board.png)

## Features

- **Users and roles:** Student, IT support (`itil`), and Admin users with role-based access control.
- **Custom table and form:** `University IT Issues` table and form for structured campus issue reporting.
- **Incident, Problem, and Change Management:** Incidents are logged and assigned, recurring incidents are linked to a Problem for root-cause analysis, and fixes go through a Change Request with approval.
- **Reports and dashboards:** Priority and assignee breakdown charts combined on an **IT Helpdesk Overview** dashboard.
- **Visual Task Boards:** Kanban-style boards (`New → In Progress → Resolved → Closed`) for tracking live ticket progress.
- **Virtual Agent:** Conversational chatbot for raising issues, checking ticket status, and answering basic FAQs.

![Report: University IT Issues grouped by assignee](docs/screenshots/report-incidents-by-assignee.png)

## Tech Stack

ServiceNow (Personal Developer Instance) · ITSM (Incident, Problem, Change) · Custom Tables & Forms · Reports & Dashboards · Visual Task Boards · Virtual Agent · ITIL Practices

## Architecture

```
Student / Staff ──(Form or Virtual Agent)──▶ Incident
                                               │  recurring incidents linked
                                               ▼
                                            Problem ──(root cause)──▶ Change Request ──(approval)──▶ Implemented
                                               │
IT Support (itil role) ◀── Visual Task Board ──┘──▶ Reports ──▶ IT Helpdesk Overview Dashboard
```

## Getting Started

This is a configuration project built inside a ServiceNow Personal Developer Instance (PDI). To explore or recreate it:

1. Read the step-by-step build and screenshots in [`TrackMyIssue.pdf`](TrackMyIssue.pdf).
2. Request a free Personal Developer Instance at [developer.servicenow.com](https://developer.servicenow.com).
3. Follow the modules in the report in order: users & roles → custom table & form → Incident → Problem → Change → reports & dashboard → Visual Task Board → Virtual Agent.

## Folder Structure

```
track-my-issue-servicenow/
├── docs/
│   └── screenshots/        # Screenshots used in this README
├── LICENSE
├── README.md
└── TrackMyIssue.pdf        # Project report with step-by-step screenshots
```

## Author & Contributions

Team project by **Ayyappa Reddy Nandipati**, Kowshik Jallipalli and Yeswanth Sai Raghuram Pydeti.

**My contributions:**
- Configured the custom `University IT Issues` table, form layout, and role-based access (`itil` / student / admin).
- Built the Incident → Problem → Change Management workflow, Visual Task Board, and IT Helpdesk Overview dashboard.
- Set up the Virtual Agent topic for ticket creation and status lookup.

**Ayyappa Reddy Nandipati** — ServiceNow CSA & CAD  
[LinkedIn](https://www.linkedin.com/in/ayyappareddynandipati) · [Portfolio](https://ayyappareddy.vercel.app) · ayyappareddynandipati@gmail.com

## License

This project is licensed under the [MIT License](LICENSE).
