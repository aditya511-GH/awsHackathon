# ArcLight: SmartFix
## Requirements Document

## 1. Introduction

ArcLight: SmartFix is an AI-powered centralized citizen–government complaint management platform designed to improve efficiency, transparency, and accountability in civic issue resolution.

The system enables intelligent complaint classification, smart routing, real-time tracking, and performance monitoring.

---

## 2. Functional Requirements

### 2.1 User Management
- Citizens must be able to register and log in securely.
- Government officials must have role-based access.
- Admin panel for system monitoring.

### 2.2 Complaint Submission
- Users can submit complaints with:
  - Title
  - Description
  - Category
  - Location (map-based selection)
  - Image upload (optional)
- System generates unique complaint ID.

### 2.3 AI-Based Priority Classification
- System must classify complaints into:
  - Urgent
  - Medium
  - Normal
- AI model analyzes complaint text to determine severity.

### 2.4 Smart Routing
- Automatically assign complaint to appropriate department.
- Prevent manual misrouting.

### 2.5 Real-Time Tracking
- Citizens can track complaint status:
  - Submitted
  - In Progress
  - Escalated
  - Resolved
- Notifications for status updates.

### 2.6 Follow-Up & Escalation
- Automated reminders for pending complaints.
- Escalation if unresolved beyond defined SLA.

### 2.7 Analytics Dashboard
- Department performance metrics.
- Resolution time analysis.
- Complaint heatmap visualization.

---

## 3. Non-Functional Requirements

### 3.1 Scalability
- Must support municipal to national scale.
- Cloud deployment compatible.

### 3.2 Performance
- AI classification response < 3 seconds.
- Dashboard loads within 2 seconds.

### 3.3 Security
- Role-based access control.
- Encrypted data transmission (HTTPS).
- Secure authentication (JWT/OAuth).

### 3.4 Reliability
- 99% uptime target.
- Automated logging and monitoring.

---

## 4. System Constraints

- Must integrate with government APIs.
- Must use open-source technologies.
- Cloud-ready architecture.

---

## 5. Assumptions

- Government departments provide API access.
- Internet access available to users.
