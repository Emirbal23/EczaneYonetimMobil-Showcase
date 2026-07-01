# Eczane Yonetim Mobile App

A role-based pharmacy and medication management mobile application built with React Native and TypeScript as a Computer Engineering graduation project. The project models real pharmacy workflows for both pharmacists and customers, combining mobile UX, backend-connected flows, authentication, reminders, location-based pharmacy search, and PostgreSQL-backed operational data.

> The production source code is kept in a private repository for intellectual property and security reasons. Private code access can be provided upon request for technical review, hiring processes, or formal evaluation.

## Project Focus

Eczane Yonetim was designed as more than a static mobile UI. It represents an end-to-end product flow where different user roles interact with pharmacy operations through a mobile app and a backend API.

The application focuses on two primary user groups:

- **Pharmacists:** manage stock, medicine records, reservations, pharmacy profile details, staff records, financial activity, and inter-pharmacy supply scenarios.
- **Customers:** track active medicines, manage home medicine records, receive medication reminders, create pharmacy appointments, and discover nearby pharmacies.

## App Screens

The screenshots below are real simulator captures from the application. Additional screens can be added to the `App Images/` folder.

| Login | Pharmacist Dashboard | Stock Management |
| --- | --- | --- |
| <img src="App%20Images/login.png" width="220" alt="Login screen"> | <img src="App%20Images/pharmacist-dashboard.jpg" width="220" alt="Pharmacist dashboard"> | <img src="App%20Images/stock-management.jpg" width="220" alt="Stock management"> |

| Stock Detail | Incoming Reservations | Create Appointment |
| --- | --- | --- |
| <img src="App%20Images/stock-detail-form.jpg" width="220" alt="Stock detail form"> | <img src="App%20Images/incoming-reservations.jpg" width="220" alt="Incoming reservations"> | <img src="App%20Images/create-appointment.jpg" width="220" alt="Create appointment"> |

| Medicine Appointments | Pharmacy Profile | Calendar |
| --- | --- | --- |
| <img src="App%20Images/medicine-appointments.jpg" width="220" alt="Medicine appointments"> | <img src="App%20Images/pharmacy-profile.jpg" width="220" alt="Pharmacy profile"> | <img src="App%20Images/calendar.png" width="220" alt="Calendar"> |

| Medicine Schedule | Customer Home | Staff Management |
| --- | --- | --- |
| <img src="App%20Images/medicine-schedule.png" width="220" alt="Medicine schedule"> | <img src="App%20Images/customer-home.png" width="220" alt="Customer home"> | <img src="App%20Images/staff-management.jpg" width="220" alt="Staff management"> |

## Core Features

- Multi-role mobile experience for pharmacist and customer workflows
- Role-based login, navigation, and access control
- Pharmacy dashboard and operational overview
- Medicine stock management and stock detail forms
- Medicine catalog and product record management
- Customer medication tracking and home medicine cabinet
- Medication scheduling and local reminder notifications
- Appointment and pickup reservation workflows
- Incoming reservation management for pharmacies
- Pharmacy profile and location setup
- Location-based pharmacy discovery
- Inter-pharmacy supply and listing scenarios
- Backend-connected flows using REST APIs and PostgreSQL

## Technical Stack

| Area | Technologies |
| --- | --- |
| Mobile | React Native, TypeScript |
| State & Navigation | Redux Toolkit, React Navigation, AsyncStorage |
| Notifications | Notifee |
| Backend | Node.js, TypeScript, REST API |
| Database | PostgreSQL |
| Product Capabilities | Token auth, role-based access, location services, operational workflows |

## Architecture Overview

The mobile app is organized around feature-driven screens, shared UI components, and role-specific navigation. Pharmacist and customer experiences are separated by user role while still sharing common infrastructure for authentication, state management, and backend communication.

The backend supports the mobile application through REST endpoints, PostgreSQL tables, and token-based authentication. This allows the project to demonstrate practical product engineering concepts such as API-backed screens, relational data modeling, role-specific permissions, and real workflow state.

## What This Project Demonstrates

- Building a mobile product around real operational user roles
- Designing reusable React Native screens with TypeScript
- Connecting mobile workflows to backend APIs and relational data
- Handling authentication, reminders, location, and role-based access in one application
- Translating a graduation project into a product-style mobile experience
- Thinking through pharmacy-specific workflows instead of building generic demo screens

## Repository Structure

This public repository is a portfolio showcase. It intentionally contains only:

- Project description
- Feature and architecture summary
- Real app screenshots
- Developer and contact links

The full implementation repository is private and includes the React Native source code, backend API, database migrations, seed data, and development scripts.

## Source Code Access

Source code is not publicly published. If a company, reviewer, or technical interviewer needs to inspect the implementation, private repository access can be granted on request.

## Developer

**Emirhan Bal**  
Computer Engineering Student | React Native Developer | TypeScript | Mobile & AI-Integrated Product Workflows

- GitHub: [github.com/Emirbal23](https://github.com/Emirbal23)
- LinkedIn: [linkedin.com/in/emirhan-bal-551239253](https://www.linkedin.com/in/emirhan-bal-551239253/)
