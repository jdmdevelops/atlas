# Domain (MVP)

## Domain model at a glance

**Enrollment is the core of Atlas.** It records one student in one class: their status, payment standing, separate class and practical hour totals, dated attendance, service counts, and kit checkoffs.

- **Program defines what’s required.** It holds the instruction-hour target, required counts for named services, and the kit checklist.
- **Class is a scheduled run of a program.** It has one instructor, at most eight enrollments, and a phase: course-work or clinics.
- **Student is a person who can enroll over time.** Each enrollment belongs to one student and one class, so records remain separate if a student takes Esthetics and later Master Esthetics.

The admin updates enrollment records across classes. A student can read their own enrollment. These are two views of the same record, not separate sources of truth.

## Admin flow

The admin works across classes. She opens a class, then an enrollment.

On an enrollment she maintains:

- payment standing: up to date, paid in full, or behind
- attendance
- class hours and practical hours, as separate totals
- a count for each required service
- which kit parts have been received
- enrollment status: in progress, completed, or withdrawn

## Student flow

The student reads their own enrollment. It presents three areas:

1. **Progress.** Class hours, practical hours, attendance, and service counts against the program’s requirements.
2. **Kit.** Parts received and parts still outstanding.
3. **Payment standing.** Up to date, paid in full, or behind.

## Objects

### Program

The catalog course. It has no dates; a class is one scheduled run of a program.

| Program | Published length | Prerequisite the admin checks |
|---|---|---|
| Esthetics | 600 hours, about 6 months | none |
| Master Esthetics | 600 hours, about 6 months | a completed esthetics course, here or elsewhere |

A program defines the requirements an enrollment is measured against:

- an instruction-hour target
- a count target for each named required service
- the kit parts for that course

Esthetics kit: facial supplies, waxing essentials, professional tools, starter products, state board kit.

Master Esthetics kit: welcome gift, digital textbook, online learning platform, Circadia backbar access, chemical peel kit, state board kit, microdermabrasion machine, dermaplane handle, lymphatic drainage tools.

The published length is 600 hours. How that splits into the instruction-hour target, class hours, and practical hours is unconfirmed. Service-count targets are also unconfirmed. “30 facials” is an illustration, not a stored quota.

### Class

One scheduled run of a program. It has one instructor and at most eight enrollments. An instructor can run more than one class at a time. The usual arrangement is one class in course-work and another in clinics.

A class has a phase:

- **Course-work.** Students complete course instruction. Instruction can be in person, online, or a mix of both.
- **Clinics.** The class is in person. Students perform services on clients.

A class moves from course-work into clinics. It can be entirely in person or hybrid; delivery format does not determine its phase.

### Student

A person who can be enrolled. The MVP keeps their name, email, and phone. One student can have more than one enrollment over time, such as Esthetics followed by Master Esthetics.

### Enrollment

One student in one class. This is the spreadsheet row.

It holds:

- status: in progress, completed, or withdrawn
- payment standing: up to date, paid in full, or behind
- class-hour total
- practical-hour total

Payment standing is the whole money model for the MVP. Prices, discounts, due dates, and any separate money sheet are out of scope.

### Attendance

A dated mark that an enrollment was kept for a class meeting. Attendance is its own list and is separate from the hour totals. The mark values beyond “kept” are unknown.

### Service progress

A program names each required service and its required count. The enrollment stores how many of each service the student has completed. These counts support graduation progress. Public booking stays in GlossGenius.

### Kit receipt

A program lists the kit parts for its course. Each enrollment records whether the student has received each part.

## Relationships and domain rules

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

- A class belongs to one program, has one instructor, has at most eight enrollments, and is in course-work or clinics.
- An enrollment belongs to one student and one class. A student can have only one enrollment in the same class.
- An enrollment’s kit receipts can refer only to kit parts belonging to its class’s program. There can be only one receipt per enrollment and kit part.
- An enrollment has one attendance mark per date.
- Service progress is recorded once per enrollment and service target.
- Hour totals and payment standing belong to the enrollment. The instruction-hour target belongs to the program.

## Domain boundaries and unresolved rules

Progress calculations remain undefined until the admin confirms the hour, service, and attendance rules. Do not treat the published 600 hours or the illustrative “30 facials” as graduation requirements.

The admin is the primary user. These answers determine how enrollment progress is interpreted:

| Question | Answer |
|---|---|
| For each program, how many instruction hours are required, and do class hours and practical hours both count toward that number? | |
| For each program, which services must a student complete, and how many of each? | |
| On a class day, what attendance marks are recorded, and should attendance be looked up by date? | |

## Later

These capabilities can be considered without changing the core MVP records:

- inquiries from the marketing site, before a student is in a class
- a ledger behind payment standing
- a read from GlossGenius that fills service counts
- an instructor view limited to that instructor’s classes
- a dated hour log behind the two hour totals
- meeting dates for course-work and clinics, including whether each course-work meeting is in person or online
