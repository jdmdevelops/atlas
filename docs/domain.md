# Domain (MVP)

## Domain model at a glance

**Enrollment is the core of Atlas.** It replaces one spreadsheet row: one student in one class, with a status, payment standing, separate class and practical hour totals, dated attendance, service counts, and kit checkoffs.

- **Program defines what’s required.** It holds the instruction-hour target, required counts for each named service, and the kit checklist.
- **Class is a scheduled run of a program.** It has one named instructor, at most eight enrollments, and moves from course-work to clinics.
- **Student is a person who can enroll over time.** Each enrollment belongs to one student and one class, so a student can take Esthetics and later Master Esthetics without mixing their records.

The admin updates enrollments across classes. The student gets a read-only view of their own enrollment, organized into progress, kit, and payment standing. These are two views of the same record, not separate sources of truth.

## Domain details

Atlas is a system meant to be intuitive and insightful for both the admin and the student.

The MVP is the record of one class and of each student in it. An enrollment holds payment standing, attendance, hours, service counts, and which kit parts have been received. The admin keeps those facts current. The student reads their own enrollment.

## Admin flow

The admin works across classes. She opens one class (one instructor, at most 8 students, in either course-work or clinics), then one enrollment.

On that enrollment she keeps:

- payment standing: up to date, paid in full, or behind
- attendance
- class hours and practical hours, as separate totals
- a count for each required service
- which kit parts have been received

She can mark the enrollment in progress, completed, or withdrawn.

## Student flow

The student sees one enrollment. Three readings sit on it:

1. **Progress.** Class hours, practical hours, attendance, and service counts against what the program requires.
2. **Kit.** Parts received, and parts still outstanding.
3. **Payment standing.** Up to date, paid in full, or behind.

The student sees only that enrollment.

## Objects

### Program

The catalog course. It has no dates. A class is one scheduled run of a program.

| Program | Published length | Prerequisite the admin checks |
|---|---|---|
| Esthetics | 600 hours, about 6 months | none |
| Master Esthetics | 600 hours, about 6 months | a completed esthetics course, here or elsewhere |

The program defines three things the enrollment is measured against:

- an instruction-hour target
- a service target for each named service (a count, such as facials)
- the kit parts for that course

Esthetics kit: facial supplies, waxing essentials, professional tools, starter products, state board kit.

Master Esthetics kit: welcome gift, digital textbook, online learning platform, Circadia backbar access, chemical peel kit, state board kit, microdermabrasion machine, dermaplane handle, lymphatic drainage tools.

The published length is 600 hours. How that splits into the instruction-hour target, class hours, and practical hours is still unconfirmed. Service-count targets are unconfirmed. The example “30 facials” is an illustration, not a stored quota.

### Class

One scheduled run of a program. It has one instructor and at most 8 enrollments. The instructor is a name on the class. One instructor runs more than one class at a time. The usual pair is one class in course-work and another in clinics.

A class has a phase:

- **Course-work.** Students complete course instruction. Instruction can be in person, online, or a mix of both.
- **Clinics.** The class is in person. Students perform services on clients.

A class moves from course-work into clinics.

A class can be entirely in person or hybrid. Delivery format does not determine the class phase.

No new delivery-format field or phase is needed for the MVP. If scheduling requires it later, track delivery at the meeting level.

### Student

The person who can log in and be enrolled. The MVP keeps their name, email, and phone. One student can have more than one enrollment over time, such as Esthetics and then Master Esthetics.

### Enrollment

One student in one class. This is the spreadsheet row.

It holds:

- status: in progress, completed, or withdrawn
- payment standing: up to date, paid in full, or behind
- class-hour total
- practical-hour total

Payment standing is the whole money model. Prices, discounts, due dates, and any separate money sheet stay outside the MVP.

### Attendance

A dated mark that an enrollment was kept for a class meeting. Attendance is its own list. It is separate from the hour totals. The mark values beyond “kept” are unknown.

### Service progress

The program names each required service and the count required. The enrollment stores how many of that service the student has completed. Those counts are what graduation progress needs. Public booking stays in GlossGenius.

### Kit receipt

The program lists the kit parts. Each enrollment records whether that student has received each part.

## Relationships

```mermaid
erDiagram
  Program ||--o{ "Class" : "runs as"
  Program ||--o{ ServiceTarget : requires
  Program ||--o{ KitPart : includes
  Student ||--o{ Enrollment : takes
  "Class" ||--o{ Enrollment : contains
  Enrollment ||--o{ Attendance : records
  Enrollment ||--o{ ServiceProgress : counts
  ServiceTarget ||--o{ ServiceProgress : measures
  Enrollment ||--o{ KitReceipt : receives
  KitPart ||--o{ KitReceipt : "checks off"
```

- A class belongs to one program, has one instructor, and is in course-work or clinics. An instructor has more than one class at a time.
- An enrollment belongs to one student and one class.
- Hour totals and payment standing sit on the enrollment. The instruction-hour target sits on the program.
- Attendance is one mark per enrollment per date.
- Service progress is one count per enrollment per service target.
- Kit receipt is one checkoff per enrollment per kit part.

## Implementation approach

Build Atlas as a Next.js and Payload CMS monolith backed by managed PostgreSQL. Run them as one Node.js application. Use Payload Admin for staff and server-rendered Next.js pages for the student portal. Configure class records to link to their enrollments so staff can start from a class and open an enrollment without building a separate admin UI or API.

| Layer | Recommendation | Why it fits Atlas |
|---|---|---|
| Backend and authentication | TypeScript, Next.js, and Payload CMS authentication | One application for the domain model, staff admin, access control, and student sign-in. |
| Database | Managed PostgreSQL | Foreign keys and database constraints can enforce relationships such as one enrollment per student/class pair and one kit receipt per enrollment/kit-part pair. |
| Staff interface | Payload Admin, configured around classes and enrollments | Staff can start from a class, open an enrollment, and update payment standing and kit receipts. |
| Student interface | Server-rendered Next.js pages and plain CSS | A small, mobile-friendly, read-only portal in the same application. Add JavaScript only when a concrete interaction requires it. |
| Hosting | A managed platform such as Render, with a paid PostgreSQL plan that includes backups | Keeps deployment and database maintenance simple. |

### Framework choices

Keep Next.js and Payload for the MVP. Payload Admin is the reason to use Next.js: it provides the staff interface while the same application serves the student portal and enforces access to enrollment records.

If Atlas gets a separate public marketing site, Astro is a good fit for that site. Keep it separate from the authenticated student portal; moving a small number of private pages to Astro would add another app and session integration without replacing the Payload Admin application.

Reconsider TanStack Start if the admin needs a purpose-built staff interface and Payload Admin does not fit the workflow. It could support a custom staff UI and student portal, but the team would need to build and maintain those staff screens and the authentication and authorization around them, or run Payload separately. That is not a reason to change the MVP stack before testing the admin workflow.

Before revisiting the stack, prototype the class → enrollment → payment and kit update flow in Payload Admin and put it in front of the admin. If it feels natural, stay with Next.js and Payload. If the admin needs a custom interface, use that concrete feedback to evaluate TanStack Start.

Staff provision student accounts; there is no public signup. Link each student record to their sign-in account. Only staff can enter Payload Admin or write enrollment data. Enforce student ownership in server-side enrollment reads. When the portal reads through Payload’s Local API, pass the authenticated user and set `overrideAccess: false`; the Local API bypasses access checks by default. Keep student accounts out of Payload Admin.

Keep the first release focused on staff updating payment standing and kit receipts, with students able to read only their own records. Test that a student cannot read another student's enrollment by changing a URL, and cannot write records through either the portal or Payload’s API.

Implement these domain rules explicitly:

- Enforce the eight-enrollment class cap within a single database transaction. Route enrollment creation through a write path that locks the class row, counts existing enrollments, and inserts the new enrollment within that same transaction, so concurrent enrollment attempts cannot exceed the limit.
- Reject kit receipts for kit parts that do not belong to the enrollment's class program on the server when creating or changing a receipt. Do not rely only on admin-form validation.
- Enforce one enrollment per student/class pair and one kit receipt per enrollment/kit-part pair with compound unique constraints added through database migrations.

Leave progress calculations out of the first release until the admin confirms the hour, service, and attendance rules. In particular, do not turn the published 600 hours into a graduation rule.

## What I’d build next

**Walk through one real enrollment with the admin before building the progress view.** Use her current spreadsheet to answer three questions: which hours count toward the program target, which services have required counts, and what attendance marks she records by date. Don’t use the published 600 hours or the illustrative “30 facials” as progress rules until she confirms them.

Then build one end-to-end slice: the admin opens a class, selects an enrollment, and updates its payment standing and a kit checkoff; the student signs in and sees those changes on their own record, with no access to another student’s enrollment. This tests the core relationship and permission boundary without depending on unresolved progress rules. Add hours, attendance, and service progress once those rules are confirmed.

## Later

These can attach without changing the MVP records:

- inquiries from the marketing site, before a student is in a class
- a ledger behind payment standing
- a read from GlossGenius that fills service counts
- an instructor login limited to that instructor’s class
- a dated hour log behind the two hour totals
- meeting dates for course-work and clinics, and whether each course-work meeting is in person or online

## Questions

The admin is the primary user. These three answers decide how an enrollment records progress. Write her answer in the second column when she gives it.

| Question | Answer |
|---|---|
| For each program, how many instruction hours are required, and do class hours and practical hours both count toward that number? | |
| For each program, which services must a student complete, and how many of each? | |
| On a class day, what attendance marks do you record, and do you look them up by date? | |
