# Incident Escalation & SLA Tracking System

A comprehensive React-based multi-role incident management system with real-time SLA tracking, role-based access control, and audit logging.

## 🚀 Features

### Role-Based Access Control
- **5 Roles**: User, Support Agent, Team Lead, Manager, Administrator
- Role-specific permissions and status transitions
- Dynamic permission checking

### Incident Management
- Create, read, update, delete incidents
- 5-state incident lifecycle (New → Assigned → In Progress → Resolved → Closed)
- Priority-based categorization (Critical, High, Medium, Low)
- Assignment capabilities based on role

### SLA Tracking
- Real-time countdown timers
- Priority-based SLA windows
- Visual SLA status indicators (On Track, Warning, Breached)
- SLA progress bar visualization

### Escalation System
- Up to 3-level escalation support
- Role-restricted escalation actions
- Visual escalation badges with animations

### Audit Logging
- Comprehensive action tracking
- Role and timestamp recording
- Filterable audit trail
- Incident-specific audit history

## 📋 Project Structure

src/
├── components/          # React components
│   ├── Header.jsx
│   ├── StatsCard.jsx
│   ├── IncidentList.jsx
│   ├── IncidentForm.jsx
│   ├── IncidentModal.jsx
│   ├── AuditLog.jsx
│   ├── Toast.jsx
│   └── Loader.jsx
├── hooks/              # Custom React hooks
│   ├── useIncidents.js
│   ├── useRole.js
│   └── useAudit.js
├── constants/          # Configuration and constants
│   ├── roles.js
│   ├── statusConfig.js
│   └── slaConfig.js
├── utils/              # Utility functions
│   ├── slaCalculations.js
│   ├── permissions.js
│   ├── formatters.js
│   └── validators.js
├── App.jsx             # Main component
├── App.css             # Styling
└── index.js            # Entry point