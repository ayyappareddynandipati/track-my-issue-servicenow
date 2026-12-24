# Track My Issue

A campus IT helpdesk built on ServiceNow ITSM, from incident to resolution. Student team project.

**Full project report:** [TrackMyIssue.pdf](TrackMyIssue.pdf)

![Task board with college IT issues in To Do, Doing and Done lanes](docs/screenshots/visual-task-board.png)

## Problem and solution

Campus IT issues, such as Wi-Fi faults or a broken projector, are hard to follow when there is no single place to record them.

This project records each issue in ServiceNow, assigns it to a person and tracks its state. It also shows how a repeated issue can become a problem record, and how the fix can go through a change request.

## Key features

- **Custom table and form:** a `University IT Issues` table with short description, priority, state, submitted by and assigned to.
- **Users and roles:** student, IT support (`itil`) and admin users.
- **Incidents:** log an issue, assign it, resolve it and add resolution notes.
- **Problems:** record the root cause behind repeated incidents.
- **Changes:** plan, approve, carry out and close a fix.
- **Reports:** charts such as issues grouped by assignee.
- **IT Helpdesk Overview dashboard:** shows charts such as incidents by technician, open problems and pending change requests in one place.
- **Visual Task Boards:** cards that move between lanes.
- **Virtual Agent:** a chatbot to raise an issue, check a ticket's status and get basic troubleshooting advice.

![Donut chart and table of University IT Issues grouped by assignee](docs/screenshots/report-incidents-by-assignee.png)

## Tech stack

- ServiceNow Personal Developer Instance (PDI)
- ServiceNow Incident, Problem and Change Management
- ServiceNow custom tables, forms, reports and Visual Task Boards

## How it works

1. A student or staff member reports an issue.
2. The issue is assigned to an IT support user.
3. IT support updates the state from New to In Progress to Resolved.
4. If the same issue keeps coming back, the incidents are linked to a problem record.
5. If the fix needs a system change, a change request is created and approved.
6. Reports and task boards show the current work.

## Recreate it

There is no code to run. The project was set up inside ServiceNow, so you rebuild it by hand:

1. Get a free Personal Developer Instance from [developer.servicenow.com](https://developer.servicenow.com).
2. Open the project report, [TrackMyIssue.pdf](TrackMyIssue.pdf).
3. Follow its sections in order: users, custom table and form, incidents, problems, changes, reports, task boards, Virtual Agent.

## Known limitations

- This is a student project with sample data. No university uses it.
- The ServiceNow update set is not in this repo, so the setup can't be imported.
- The report explains the main ideas and shows screenshots, but it does not list every setting.
- The report has no screenshots of the IT Helpdesk Overview dashboard or the Virtual Agent.

## Team

- Ayyappa Reddy Nandipati
- Kowshik Jallipalli
- Yeswanth Sai Raghuram Pydeti

**My part (Ayyappa):**

- Configured the custom `University IT Issues` table, form layout and role-based access (`itil`, student, admin).
- Built the Incident, Problem and Change Management workflow, the Visual Task Board and the IT Helpdesk Overview dashboard.
- Set up the Virtual Agent topic for ticket creation and status lookup.

## Author

Ayyappa Reddy Nandipati, ServiceNow CSA & CAD: [LinkedIn](https://www.linkedin.com/in/ayyappareddynandipati) · [Portfolio](https://ayyappareddy.vercel.app)

## License

[MIT](LICENSE)
