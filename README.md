# Univent — University Event & Workshop Management System (Requirements & Analysis)

A requirements analysis and system design project for a centralized platform to manage university events and workshops.

> This is a requirements/analysis deliverable — use cases, diagrams, and requirements specification. It does not include a working codebase.

## System Description

Univent is a centralized web-based platform connecting students, faculty, and administrators through organized university events. Students can browse and register for workshops and activities; organizers can create events and manage attendance; administrators handle approvals and quality control.

The system provides role-based dashboards, automated notifications, and analytics on participation trends, aiming to improve engagement while reducing administrative effort.

## User Roles

- **Student** — browse events, register, view event details
- **Organizer** — create/edit events, submit proposals, view attendance reports
- **Administrator** — approve/reject proposals, oversee the platform, view system-wide statistics

## Development Process Model

The project uses the **Incremental Process Model**: the system is delivered in small, manageable stages — e.g. event browsing first, then registration, then notifications and reporting. This allows early testing and feedback, reduces risk, and ensures core features work before new ones are layered on.

## Diagrams

<table>
  <tr>
    <td align="center">
      <img src="screenshots/context-diagram.png" width="280"><br>
      <b>Context Diagram</b>
    </td>
    <td align="center">
      <img src="screenshots/use-case-diagram.png" width="280"><br>
      <b>Use Case Diagram</b>
    </td>
  </tr>
</table>

**Registration Flow — Activity Diagram**

![Registration activity diagram](screenshots/registration-activity-diagram.png)

## Functional Requirements

- Users can create an account and log in (with email/password validation and account verification)
- The system displays upcoming and ongoing events, with sorting/filtering by category, date, or popularity
- Participants can register for events, with seat-availability checks and a confirmation ticket/ID generated automatically
- Organizers can submit new event proposals for admin review
- Administrators can approve or reject proposals, automatically notifying the organizer of the decision
- Admins and organizers can view event statistics and download attendance reports
- Consistent navigation across event lists, profiles, and notifications

## Non-Functional Requirements

| Category | Requirement |
|---|---|
| **Performance** | Search/filter results within 3 seconds; supports 300+ concurrent users |
| **Usability** | Simple, intuitive UI; supports both Arabic and English |
| **Reliability** | 99% uptime during academic semesters; recovers within 2 minutes after failure |
| **Security** | Login via university Single Sign-On; role-based edit/delete permissions; encrypted sensitive data |
| **Maintainability** | Modular, well-documented code — a new developer should be productive within one working day |
| **Compatibility** | Responsive across desktop/tablet/mobile; works on Chrome, Safari, and Edge |

## Example Use Case: Login

| | |
|---|---|
| **Goal** | Let the user log in using their email and password |
| **Actors** | Student, Organizer, Administrator |
| **Main flow** | User opens login page → enters email & password → system validates format → verifies against database → on success, redirects to their role-based dashboard |
| **Extensions** | Invalid email format → error shown. Unverified account → prompt to verify email. |

*(Six more use cases — Register, View Event, Register for Event, Reject/Approve Proposal, Submit Proposal, Create/Edit Event — follow the same MSS + extensions structure in the full analysis.)*

## Team

- Rahaf Al-Malki
- Aryam Al-Faifi
- Hala Al-Ghamdi
- Raseel Al-Shahrani
