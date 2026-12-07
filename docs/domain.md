# Domain (MVP)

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

- **Course-work.** The class is online and meets virtually on occasion.
- **Clinics.** The class is in person. Students perform services on clients.

A class moves from course-work into clinics.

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

## Later

These can attach without changing the MVP records:

- inquiries from the marketing site, before a student is in a class
- a ledger behind payment standing
- a read from GlossGenius that fills service counts
- an instructor login limited to that instructor’s class
- a dated hour log behind the two hour totals
- the dates of virtual meetings and clinic days, beyond the class phase

## Questions

The admin is the primary user. These three answers decide how an enrollment records progress. Write her answer in the second column when she gives it.

| Question | Answer |
|---|---|
| For each program, how many instruction hours are required, and do class hours and practical hours both count toward that number? | |
| For each program, which services must a student complete, and how many of each? | |
| On a class day, what attendance marks do you record, and do you look them up by date? | |
