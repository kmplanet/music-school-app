# Product Brief: ManaageSchoolClassApp

**Date:** 2025-11-27  
**Author:** BMad  
**Context:** Greenfield MVP for multi-school commercial use

---

## Executive Summary

ManageSchoolClassApp is an internal tool to help children’s hobbie schools efficiently manage class bookings and student voucher usage. It will launch as an MVP for internal staff use, with an architecture designed for future commercial rollout to multiple schools and eventually, student/parent-facing functionality.

---

## Core Vision

### Problem Statement

Hobbies schools have complex, paper-based or spreadsheet-driven scheduling and voucher management, which is time-consuming and error-prone. There is no convenient, scalable solution tailored for children’s hobbies schools.

### Problem Impact
Admin staff spend excessive time on manual scheduling and voucher validation. Mistakes result in misbooked lessons and lost revenue. Tracking student class entitlements is hard, reducing customer experience.

### Why Existing Solutions Fall Short

Most booking platforms are generic, lack voucher/class-pack tracking, and don’t fit the workflows of hobbies education. Product customization is often expensive or inflexible.

### Proposed Solution

Create a web application to centralize schedules, bookings, and voucher management specific to the hobbies school context. The MVP will support staff in student profile, teacher profile, teacher work sheet, booking, class management, and voucher redemption.

### Key Differentiators
- Voucher/class-pack management built-in
- Designed for the workflow of hobbies schools (e.g., recurring lessons, instrument-specific slots)
- Future-ready for multi-school and external user access

---

## Target Users

### Primary Users

- Internal admin and teaching staff of children’s music schools

### Secondary Users

- In future phases: students, parents, and external school partners

### User Journey

Staff log in to view/manage class schedules, book students for lessons, and see/consume student class vouchers. Teachers can check their own classes.
In the future, parents and students will view availability and make bookings.

---

## Success Metrics

### Business Objectives

- Reduce staff booking/admin time by 50%
- Improve accuracy of voucher redemptions
- Build foundation for multi-school expansion

### Key Performance Indicators

- Number of bookings per week
- Number of admin booking errors
- Voucher redemption rate
- Internal staff satisfaction (surveyed)

---

## MVP Scope

### Core Features

- Different school login to allow this application being able to provide service to different schools separately
- Staff accounts and permissions
- Booking management interface (create, edit, cancel lessons)
- Student Profiles, Student/class/voucher record management
- Voucher redemption and tracking
- Teacher Profiles with dashboard and class report



### Out of Scope for MVP

- Parent/student direct booking
- Email/SMS reminder to student / parents
- Payments processing
- Third-party calendar integration
- Mobile app (web responsive only)

### MVP Success Criteria

- Different school can use the service separately without mixing any data with other schools
- All classes booked through the system in first two pilot months
- No major booking errors attributable to the system
- Positive staff feedback (>75%)

### Future Vision

- Parent/student self-service bookings
- Multi-school onboarding/branding
- Payment integration

---

## Market Context

Few school-specific tools exist; leading solutions are generic or enterprise-scale. The market niche of hobbies education software is moderately competitive but lacks tailored voucher functionality.

## Financial Considerations

Initial MVP funded internally. Commercial rollout will use SaaS model (annual school licenses).

## Technical Preferences

Web-based responsive React frontend, Node.js backend, cloud-hosted, minimal dependencies. Supabase. Must scale for multiple schools/tenants.

## Organizational Context

Operated by a single school at launch; future partnerships anticipated. Designed for generic branding and easy customization.

## Risks and Assumptions

- Schools may have custom workflows requiring additional features
- Admin staff tech comfort may vary
- Data migration from legacy records could be challenging

## Timeline

- MVP build: 1-2 months
- Pilot with first school: 1 month
- Commercial/parent-facing features development: post-pilot

## Supporting Materials

- MVP workflow diagrams (TBD)
- Example user stories (TBD)
- Research summary (to be added)

---

_This Product Brief captures the vision and requirements for ManageSchoolClassApp._
