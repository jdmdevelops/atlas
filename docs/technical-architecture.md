# Technical architecture

## Application architecture

Build Atlas as a Next.js and Payload CMS monolith backed by managed PostgreSQL. Run them as one Node.js application. Use Payload Admin for staff and server-rendered Next.js pages for the student portal. Configure class records to link to their enrollments so staff can start from a class and open an enrollment without a separate admin UI or API.

| Layer | Recommendation | Why it fits Atlas |
|---|---|---|
| Backend and authentication | TypeScript, Next.js, and Payload CMS authentication | One application for the domain model, staff admin, access control, and student sign-in. |
| Database | Managed PostgreSQL | Foreign keys and database constraints can enforce relationships such as one enrollment per student/class pair and one kit receipt per enrollment/kit-part pair. |
| Staff interface | Payload Admin, configured around classes and enrollments | Staff can start from a class, open an enrollment, and update payment standing and kit receipts. |
| Student interface | Server-rendered Next.js pages and plain CSS | A small, mobile-friendly, read-only portal in the same application. Add JavaScript only when a concrete interaction requires it. |
| Hosting | Netlify for the application, with managed PostgreSQL and persistent media storage | Netlify is the project’s deployment target. Use its Next.js support and verify that the Payload application’s runtime needs are supported. |

Do not rely on local files for persistent production data. Use production-ready database and media storage services, configure production environment variables in Netlify, and include required database migrations in the release process.

## Framework choices

Keep Next.js and Payload for the MVP. Payload Admin is the reason to use Next.js: it provides the staff interface while the same application serves the student portal and enforces access to enrollment records.

If Atlas gets a separate public marketing site, Astro is a good fit for that site. Keep it separate from the authenticated student portal; moving a small number of private pages to Astro would add another app and session integration without replacing the Payload Admin application.

Reconsider TanStack Start if the admin needs a purpose-built staff interface and Payload Admin does not fit the workflow. It could support a custom staff UI and student portal, but the team would need to build and maintain those staff screens and the authentication and authorization around them, or run Payload separately. That is not a reason to change the MVP stack before testing the admin workflow.

Before revisiting the stack, prototype the class → enrollment → payment and kit update flow in Payload Admin and put it in front of the admin. If it feels natural, stay with Next.js and Payload. If the admin needs a custom interface, use that concrete feedback to evaluate TanStack Start.

## Authentication and access control

Staff provision student accounts; there is no public signup. Link each student record to their sign-in account. Only staff can enter Payload Admin or write enrollment data. Enforce student ownership in server-side enrollment reads.

When the portal reads through Payload’s Local API, pass the authenticated user and set `overrideAccess: false`; the Local API bypasses access checks by default. Keep student accounts out of Payload Admin.

The first release should let staff update payment standing and kit receipts while students can read only their own records. Test that a student cannot read another student’s enrollment by changing a URL, and cannot write records through either the portal or Payload’s API.

## Enforcing domain rules

Enforce the eight-enrollment class cap within a single database transaction. Route enrollment creation through a write path that locks the class row, counts existing enrollments, and inserts the new enrollment within that same transaction, so concurrent enrollment attempts cannot exceed the limit.

When creating or changing a kit receipt, reject it on the server if the kit part does not belong to the enrollment’s class program. Do not rely only on admin-form validation.

Enforce one enrollment per student/class pair and one kit receipt per enrollment/kit-part pair with compound unique constraints added through database migrations.

## Delivery sequence

Before building the progress view, walk through one real enrollment with the admin and use her current spreadsheet to confirm which hours count toward the program target, which services have required counts, and what attendance marks she records by date. Do not use the published 600 hours or the illustrative “30 facials” as progress rules until she confirms them.

Then build one end-to-end slice: the admin opens a class, selects an enrollment, and updates its payment standing and a kit checkoff; the student signs in and sees those changes on their own record, with no access to another student’s enrollment. This tests the core relationship and permission boundary without depending on unresolved progress rules. Add hours, attendance, and service progress once those rules are confirmed.
