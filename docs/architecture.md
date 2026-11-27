# Vehicle Management Web App — Architecture

## 1. Project Overview

The Vehicle Management Web App is a Django-based web application designed to manage an organization's vehicle fleet.

The application will allow administrators and employees to manage vehicles, vehicle allocations, trips, fuel records and maintenance records.

## 2. Project Goals

- Maintain vehicle records.
- Manage vehicle allocation to employees.
- Track vehicle returns and allocation history.
- Manage trip records.
- Track fuel consumption and expenses.
- Manage vehicle maintenance.
- Display fleet statistics through a dashboard.

## 3. Technology Stack

- Backend: Python and Django
- Frontend: HTML, CSS, JavaScript and Bootstrap
- Database: SQLite during initial development, PostgreSQL for production
- Version Control: Git and GitHub
- Deployment: Render

## 4. Planned Django Applications

- users: user management, authentication and roles.
- vehicles: vehicle registration and management.
- allocations: assigning and returning vehicles.
- trips: trip registration and history.
- fuel: fuel records and expenditure.
- maintenance: maintenance records and due maintenance tracking.
- dashboard: statistics and visualizations.

## 5. Application Architecture

The application will follow Django's Model-View-Template (MVT) architecture.

- Models: manage database structure and data.
- Views: process requests and application logic.
- Templates: display information through HTML.
- URLs: route requests to appropriate views.

## 6. Development Plan

The project will be developed in six weeks:

- Week 1: Architecture, environment and Python fundamentals.
- Week 2: Django project setup.
- Week 3: Vehicle management module.
- Week 4: Authentication and vehicle operations.
- Week 5: Fuel, maintenance and dashboard.
- Week 6: Testing, documentation and deployment.

## 7. Deployment Goal

The final application will be deployed on Render using PostgreSQL and production settings.
The project will be released as version v1.0.0.