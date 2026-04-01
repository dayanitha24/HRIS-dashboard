# HRIS Manager Dashboard — Team Availability Timeline

**Feature built:** Manager Dashboard — Team Availability Timeline + Inline Approvals

---

## What I Built

A fully functional Manager Dashboard focused on the two features that mattered most in the design phase:

1. **Team Availability Timeline** — a Mon–Sun grid showing every direct report's status (Office / WFH / Leave / Absent) for the current week, with week navigation and live coverage percentage bars beneath each day.

2. **Inline Approval Cards** — pending leave requests from direct reports only, with Approve / Decline actions that resolve in-place with no page navigation required.

---

## Why I Built It This Way

**The timeline view, not a list.** The design decision was explicit: managers think in coverage, not names. A flat list of "Sneha: on leave" tells you nothing about whether Wednesday is safe for a sprint demo. The Mon–Fri grid makes the gap visible in one glance.

**No meter, no framework.** The dashboard is a single HTML file — no React, no build step, no bundler. The data model is plain JS objects. The rendering is DOM manipulation. This was deliberate: the feature needed to be demonstrably working and readable in under 5 minutes, not a boilerplate tour.

**Approvals filtered to direct reports only.** The default view shows only the current manager's reports. This was one of the explicit design decisions from Problem 1 — flip the default. Most tools show everything and make you filter. This shows the right set first.

**Coverage bars as a secondary signal.** The coloured bars below the grid (green / amber / red) encode the % of the team available per day without requiring any calculation from the user. Wednesday being amber is more useful than a table cell saying "62%".

**Inline resolution.** Approve or Decline resolves the card in place. The confirmed state replaces the buttons immediately, and a toast confirms the action. No modal, no redirect, no "are you sure?" dialog for a routine approval.

---

## File Structure

```
hris-dashboard/
├── index.html     # Complete dashboard — all HTML, CSS, JS in one file
└── README.md      # This file
```

Open `index.html` in any browser. No server required.

---

## What I'd Do Differently With More Time

1. **Real API layer.** The status data is hardcoded. In production this would be a `/api/team/week?managerId=X&weekStart=YYYY-MM-DD` endpoint returning the same shape, with the frontend purely rendering what it receives.

2. **Conflict detection on approvals.** Before approving Sneha's leave, the system should surface: "3 of 8 team members are already off Wednesday — this would drop coverage to 37%." The data exists. The logic would take an afternoon.

3. **Mobile layout.** The timeline is horizontally scrollable on small screens but the sidebar disappears. A bottom nav + collapsible timeline were planned and cut for time.

4. **Accessibility pass.** Keyboard navigation through approval cards, ARIA labels on the timeline cells, focus management after inline approval — none of these were implemented.

5. **Optimistic UI + error recovery.** Currently, Approve fires a toast and updates DOM. With a real backend, this needs rollback handling if the API call fails.

---

## Design Decisions Traceable to Problem 1

| Design Choice in Problem 1 | Implementation |
|---|---|
| Timeline view, not list of names | `<table>` grid with Mon–Sun columns |
| Approvals filtered to direct reports only | `APPROVALS` array contains only reports; label says "Direct reports only" |
| Inline approve/reject on dashboard | `handleApproval()` resolves card without leaving the screen |
| Team availability as hero widget | Timeline is the largest panel; stat cards are secondary |
| Honest reflection: timeline breaks for large teams | Documented in "What I'd do differently" — calendar nav would be the fix |
