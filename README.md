# Smart Hostel Management System

A low-code based Hostel Management application built using "Zoho Creator" to automate hostel operations like student registration, room allocation, fee management, and complaint tracking.

---

#Project Overview

The Smart Hostel Management System is designed to simplify hostel administration by digitizing manual processes.  
It provides a centralized system to manage students, rooms, payments, and complaints efficiently.

---

# Features

#Student Management
- Student Registration
- Hostel Stay Start Date Tracking
- Room Assignment via Lookup
- Automatic Room Linking in Complaint & Fee Forms

#Room Management
- Room Number & Room Type (Single / Double / Triple)
- Capacity Tracking
- Automatic Fee Calculation based on Room Type

#Fee Management
- Auto Fee Calculation:
  - Single Room → ₹85,000
  - Double Room → ₹75,000
  - Triple Room → ₹65,000
- Payment Date Tracking
- Automatic Status Update (Pending → Paid)
- Due Reminder Email Workflow

#Complaint Management
- Complaint Submission
- Auto Priority Setting
- Status Tracking (Open / In Progress / Resolved)
- Auto Resolution Date
- Admin Email Notification

---

#Workflows Implemented

- Auto-fill Room when Student selected
- Auto-set Fee based on Room Type
- Lock/Control Amount field
- Email reminders for pending payments
- Auto-update complaint status
- Scheduled workflows for due tracking

---

#Database Structure

 Forms Used:
- Students
- Rooms
- Fee_Payment
- Complaints

 Relationships:
- Student → Room (Lookup)
- Fee_Payment → Student (Lookup)
- Complaint → Student (Lookup)

---

