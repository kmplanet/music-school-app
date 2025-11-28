# Brainstorm: ManageSchoolClassApp

**Date:** 2025-11-27
**Facilitator:** BMad 

---

## Goal
Generate creative ideas, features, user journeys, and pain points for a school class scheduling and voucher management system—built for multiple hobbies schools, but launching as an internal MVP.

---

## Big Questions

- What would make scheduling and voucher management radically easier for admin and teachers?
- What does “frictionless” booking look like for staff?
- What future features would delight parents and school management?
- What security concerns should be considerate?

---

## Pain Points & Problems (for Staff)

- Manual spreadsheet scheduling takes too much time
- Overbooking or double-booking rooms/classes
- Voucher tracking is confusing
- Teachers sometimes don’t know up-to-date schedules
- No way to see real-time student eligibility/usage
- Report to summarise bookings and voucher usage

---

## Dream Features

- School account system: each school manages its own users and data
- "Class pack" management: buy xx classes, track credits/vouchers automatically
- Teacher dashboard: all upcoming and past classes, stats, and earnings
- Admin can drag-and-drop to arrange schedules
- Missed lesson management (record, reschedule, credit policy enforcement)
- Color-coded calendar views for classes/teachers/rooms
- Student profile: class history, voucher balance
- Alerts when a voucher is about to expire
- Multi-language support for schools in different regions
- Class note for teacher to take for different students

---

## User Journeys

- **Admin books a class:**
  - Finds open slot, adds student, assigns teacher & room, selects voucher to redeem
  - System warns if student has no valid voucher
- **Teacher checks their day:**
  - Logs in, sees all today’s classes + any changes since last login
  - Can mark attendance and optionally note lesson highlights
- **Parent asks about lessons left:**
  - Admin checks student’s profile, quickly answers

---

## Out-of-the-Box Ideas
- QR-code attendance: teachers or students scan on arrival
- Admin “undo” for class changes/mistakes
- Onboarding checklist for new schools
- Embed a chat or notification system for last minute changes
- Automatic email/SMS reminders for bookings

---

## Technical Considerations
- Supabase backend for authentication, real-time data, multi-tenancy
- React for speedy UI, simple calendar integrations
- Possible future integration: Google Calendar sync

---

## MVP vs. Later
- **MVP:** internal-only, manual comms, core scheduling/voucher functions
- **Later:** external access for parents, payments, communications

---

## Open Questions
- How should voucher policies differ by school type?
- What roles are needed (admin, teacher, owner, parent)?
- Are there legal/privacy or data retention concerns with minors’ records?

---

## Next Steps
- Prioritize dream features for MVP vs. backlog
- Validate major pain points with real admin/teachers
- Align brainstorm insights with Product Brief and Research

---
