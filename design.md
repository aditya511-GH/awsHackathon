# ArcLight: SmartFix
## System Design Document

---

## 1. System Architecture Overview

The system follows a modular, cloud-ready architecture:

Client Layer (Frontend)
→ API Layer
→ AI Classification Layer
→ Routing Engine
→ Database
→ Notification Service
→ Analytics Module

---

## 2. High-Level Architecture

### 2.1 Frontend
- React.js with Vite
- Responsive UI using HTML, CSS, JavaScript
- Map integration using Leaflet.js

### 2.2 Backend (Conceptual)
- REST API Server
- Authentication middleware
- Complaint management service

### 2.3 AI Layer
- NLP-based text classification model
- Classifies complaint severity (Urgent / Medium / Normal)
- Can be deployed via cloud ML services

### 2.4 Smart Routing Engine
- Rule-based + AI hybrid routing
- Maps complaint category to department

### 2.5 Database
- User data
- Complaint records
- Status logs
- Department details

(Relational DB like PostgreSQL or cloud-managed DB)

### 2.6 Real-Time Communication
- PeerJS for real-time updates
- Notification system (push/email/SMS-ready)

### 2.7 Analytics & Visualization
- Dashboard with:
  - Resolution time charts
  - Complaint frequency graphs
  - Location-based heatmaps

---

## 3. Data Flow

1. User submits complaint
2. API receives request
3. AI model analyzes description
4. System assigns priority
5. Routing engine assigns department
6. Database stores complaint
7. Notification sent to department
8. Citizen receives tracking updates

---

## 4. Deployment Architecture

- Cloud-hosted backend
- Scalable container-based deployment
- API Gateway for secure access
- Load balancer for high traffic handling

---

## 5. Security Design

- JWT-based authentication
- Role-based authorization
- Encrypted communication (HTTPS)
- Input validation and sanitization

---

## 6. Scalability Design

- Modular microservice-friendly structure
- Independent scaling of:
  - AI service
  - API service
  - Database
- Cloud autoscaling support

---

## 7. Future Enhancements

- Multilingual AI complaint analysis
- Voice-based complaint submission
- Predictive analytics for recurring civic issues
- Integration with smart city IoT sensors
