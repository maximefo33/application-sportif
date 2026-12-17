# Application sportif

A cross-platform sports coaching and workout-tracking product concept, developed as a self-directed learning project.

> **Project status:** The interactive prototype is being prepared and has not yet been implemented. Planned capabilities are not presented as working features.

## Project overview

Application sportif explores how coaching, workout planning, nutrition guidance, and progress reviews could come together in one product for mobile, tablet, and desktop. It is designed as one application with shared foundations and role-specific experiences, not as three separate products.

The project addresses a common organizational challenge: training plans, workout records, nutrition guidance, and progress updates can be scattered across tools. The intended product brings these activities into a coherent experience while keeping access appropriate to each user's role.

This is a self-directed project developed independently and without compensation. It may eventually be offered as a personal gift to someone working in sports coaching. No recipient identity, contact details, private business name, or branding are included in this public repository.

## Product spaces

The following describes the intended product scope. None of these capabilities is currently confirmed as implemented.

### Coach space

The coach space is intended to support client management, individual records, program creation, performance reviews, nutrition planning, weekly reports, and personalized feedback.

Its dashboard is planned as a practical management workspace, with access to separate online and in-person coached-user lists, individual records, and reports. On desktop, persistent navigation and useful actions should take priority over decorative statistics. Those coaching arrangements belong to the same application and training system. In-person coached users may also train independently and record those sessions themselves.

An individual record is intended to bring together account and profile information, the active program, workout history, nutrition plan, weekly reports, progress photos, and coach feedback, with access and editing rights defined for each data category.

The coach should be able to record an in-person session on a coached user's behalf. The resulting history should identify who entered the data, when the session took place, and whether it was supervised or independent when known. Coach-entered and user-entered records should contribute to the same history without counting one session twice. Real-time editing from multiple devices is not assumed and would need separate validation.

### Coached-user space

The coached-user space is planned primarily for smartphone use. Its home view is intended to bring together progress, the next available workout, the program, nutrition, weekly reports, and primary navigation. Users should also be able to access exercise instructions, performance history, and coach feedback.

Coached users should be able to choose when to complete an available workout within their assigned program. The completion date and actual performance should be recorded; a workout that was only scheduled must not be treated as completed. Planned workout states include scheduled, started, completed, abandoned, and not reported; the rules for assigning these states remain to be defined.

The workout flow is intended to present one exercise at a time, with horizontal swipe navigation to move forward or back and an accessible alternative. During a workout, users are expected to record loads and repetitions for each set, with optional comments or perceived effort. The experience may include rest periods, target loads, coach instructions, and authorized external exercise demonstrations. A workout should be resumable after interruption.

The prescribed exercise order and the order actually followed are separate records. Users may start with any exercise in a session; changing the performed order must not alter the coach's program. Skipped, interrupted, resumed, or partially completed exercises should remain distinguishable.

### Independent-user space

The independent-user space is intended for creating personal workouts, selecting exercises, recording sets, repetitions, loads and rest periods, and reviewing personal history and progress. It remains distinct from personalized coaching: independent users should not gain access to coached programs, coaching nutrition plans, individual coaching reports, or feedback reserved for authorized coached users.

This space is planned as part of the shared application and may be controlled through configuration. Disabling access should not automatically delete accounts or their data. If an account later becomes coached, access to coaching information must depend on explicit authorization rather than being granted retroactively.

## Planned product capabilities

### Programs and training

Coaches are expected to create sessions and organize exercises with sets, repetitions, rest periods, optional target loads, instructions, and demonstration links. The data model may need to support training methods such as supersets, dropsets, and variable sets or repetitions; their exact behavior remains to be confirmed before implementation.

Workout records are intended to preserve the session date, exercise-level performance, actual exercise order, completion state, and the author of a coached-user session when relevant. Performance comparisons should prioritize absolute load change, account for repetitions and comparable conditions, and present percentage change as secondary information; body-weight changes should be presented separately from exercise performance.

### Nutrition and food equivalences

The coach space is intended to prepare nutrition plans, including training-day and rest-day options. Coached users are intended to consult their assigned meals, foods, quantities, units, nutrition values, and hydration guidance; they are not expected to freely change coach-set goals or log every food they consume.

A food-equivalence converter is part of the product vision. A user would choose a planned food and quantity, select a replacement food, and see a calculated equivalent. Reliable results depend on documented rules: the nutritional basis used (such as calories or selected macronutrients), source and version of food data, raw or cooked weights, edible portions, units, rounding, and acceptable variance. These rules and calculations are not yet implemented or validated.

### Weekly reports

Weekly reports are intended to distinguish two kinds of information:

1. **User-reported information:** for example, weight, measurements, sleep, energy, stress, habits, comments, and progress photos.
2. **Recorded workout performance:** sessions actually performed, exercises, actual exercise order, loads, repetitions, and related comments.

The coach is intended to have one overview of reports, with filtering by coaching arrangement and week, access to the individual report, and follow-up actions such as reminders. Planned report statuses are complete, incomplete, and pending; their rules and required fields still need to be defined. Programmed sessions must never be confused with completed sessions.

### Coach feedback and suggestions

Personalized feedback may be associated with a coached user and a particular weekly report. Coached users are expected to be able to view previous feedback and reply in writing; a full instant-messaging service is not required for the initial product.

Exercise demonstrations may use external YouTube links for authorized coached users. The application is not intended to host those videos, and access controls cannot prevent a recipient from copying or sharing an external link.

Video feedback may eventually capture a shared screen or window, camera, and microphone, with a movable camera overlay and a preview before sending. This capability depends on platform and permission support and requires a technical prototype before compatibility can be claimed. User suggestions and feedback management are also being considered for a later stage.

## Architecture and technical vision

The intended architecture has a common application foundation for all three spaces, with role-specific interfaces and permissions. Authorization must be enforced by the server for protected data and actions; hiding a page or button alone is not sufficient. Access to one coached user's information must not expose another user's records.

Workout continuity is a future design requirement: save changes locally as they are entered, allow an interrupted session to resume, and synchronize pending changes when connectivity returns. The design must preserve local data after synchronization errors, indicate synchronization state, prevent duplicate records on retry, and detect conflicts rather than silently overwrite newer data. Local data protection, account changes, and deletion behavior must also be addressed.

Automated server backups, a documented retention policy, and tested restoration are planned requirements. Backup frequency, recovery objectives, media storage and retention, and related costs remain to be decided. The initial product does not require a complete archive of every past program version: actual workout history should remain available when an active program changes.

No programming language, framework, database, hosting platform, or final architecture has been confirmed. Options will be evaluated against cross-platform needs, offline support, accessibility, security, maintainability, media capabilities, cost, and learning goals.

## Privacy, security, and compliance

This public repository must not contain real user or coaching records, personal photographs, private identities or business information, credentials, API keys, tokens, or confidential internal documents. Examples, prototype data, and future demonstrations must use fictional information. Recipient-specific branding and customization are out of scope for the public project presentation.

Data minimization, clear purposes, role-based access, secure sessions, protected communications, safe secret handling, retention and deletion rules, and separation of development and production data are design requirements to address before implementation and release. Progress-photo retention is planned around a three-month standard period; longer retention would require explicit consent, and marketing use would require separate authorization. These rules have not yet been implemented or validated.

Applicable privacy and legal obligations, including GDPR and relevant CNIL guidance, must be assessed for the service that is actually built and operated. Accessibility references to assess include WCAG, RGAA, Directive (EU) 2019/882, and applicable French implementing rules; their applicability must be confirmed. No legal compliance, certification, or production readiness is claimed.

## Accessibility

Accessibility is a future design and validation goal, not a claim of current conformance. Planned considerations include:

- Keyboard navigation and clear labels.
- Compatibility with screen readers.
- Sufficient color contrast and states that do not rely on color alone.
- Appropriately sized touch targets.
- Accessible alternatives to gesture-based navigation, including horizontal exercise swipes.
- Usability checks across mobile, tablet, and desktop layouts.

WCAG, RGAA, and any applicable accessibility obligations will be considered and assessed as the product is designed and tested. No conformance has yet been verified.

## Development priorities and roadmap

The product brief identifies an initial priority around the shared foundation: accounts, authentication, roles and permissions; coach and coached-user experiences; client records and programs; workout recording and history; nutrition and food equivalences; weekly reports; security; and essential tests. Offline workout continuity, server backups, and controlled access to the independent-user space are also design priorities.

Written and video feedback, report follow-ups, and suggestion management are planned for a later stage. Screen, camera, and microphone capture must first pass a platform-specific feasibility prototype. Advanced analytics, automation, and broader commercial expansion are later possibilities, not current commitments.

The immediate project phase is preparing a navigable, visually polished interactive prototype with fictional data. The indicative roadmap is:

1. Refine the user journeys and unresolved product rules.
2. Prepare and review the interactive prototype for the three spaces.
3. Evaluate technical options and document decisions.
4. Implement selected behavior incrementally, with permissions and data handling included.
5. Test and document verified behavior before describing it as operational.

## Project status

- **Current phase:** Preparing the interactive prototype.
- **Prototype:** In preparation; not yet implemented.
- **Implemented features:** None confirmed yet.
- **Tested and validated features:** None confirmed yet.

Planned capabilities, prototype simulations, implemented behavior, and tested behavior will be reported separately as the project progresses.

## Technologies

No technologies have been confirmed yet. This section will be updated only after choices have been evaluated and verified.

## Installation and running

Installation and run instructions will be added when the project structure and technologies are established. No setup commands are available at this stage.

## Testing and quality

Testing practices and tooling will be selected with the implementation. The planned quality approach includes unit, integration, and functional tests; role, permission, and data-isolation checks; responsive and accessibility checks; security and regression testing; and scenarios for offline entry, recovery, synchronization, duplicate prevention, and conflicts.

The development approach is intended to be vertical: each feature should connect the relevant interfaces, backend, data storage, permissions, and tests. No test suite or test result is claimed at this stage.

## Learning approach

This project is developed independently and without compensation as a practical, self-directed learning effort. Work is intended to progress from understanding the need and designing the experience to evaluating technical options, implementation, testing, and documentation. AI tools may support that work, while the developer remains responsible for understanding, reviewing, and validating decisions and changes.

## Skills and learning areas

These are areas to learn and practice, not claims of existing mastery. Their status may be updated as the project progresses:

- Requirements analysis and product design.
- User interface design.
- Frontend and backend development.
- Software architecture and database management.
- Roles, permissions, and data protection.
- Testing and debugging.
- Git and GitHub.
- Documentation and maintenance.
