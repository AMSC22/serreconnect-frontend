# SmartGreenHouse — Connected Greenhouse Monitoring Interface

SmartGreenHouse is a collaborative IoT project developed in 2025 during a three-month training cohort at **Orange Digital Center Cameroon**.

The project aims to provide a web interface for monitoring and controlling a connected agricultural greenhouse.

This repository contains the frontend application.

## My Contributions

As part of the project team, I was responsible for:

- Designing the user interface.
- Developing the web frontend.
- Developing the backend API.
- Contributing to the deployment of the application.

The project combined web development with connected sensors and greenhouse monitoring.

## Deployment Status

- **Frontend:** deployed on Netlify and Vercel.
- **Backend:** previously hosted on Railway; the service is no longer active.
- **Current limitations:** features requiring backend communication, including authentication and sensor-control operations, are unavailable while the backend remains inactive.

The frontend may still be accessible, but its availability does not mean that the complete application is currently operational.

## Technologies

The project combines web development and IoT technologies.

- Web frontend
- REST API
- Connected sensors
- Arduino-based hardware

The exact frontend framework, backend framework and sensor models should be documented according to the actual implementation.

## Local Installation

### Prerequisites

- Node.js
- npm
- Git

Clone the repository:

```bash
git clone https://github.com/amsc22/serreconnect-frontend.git
cd serreconnect-frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

The terminal will display the local URL for accessing the application.

## Backend Integration

The frontend depends on the backend API for features such as authentication and greenhouse control.

To restore these features locally, configure the frontend with the URL of a running backend and ensure that the required API endpoints and cross-origin settings are correctly configured.

Refer to the source code for the exact environment variables and API configuration.

## Project Context

**Program:** Orange Digital Center Cameroon  
**Year:** 2025  
**Duration:** Three-month training cohort  
**Project type:** Collaborative IoT and web development project

## Author

**Azangmo Cédric**

- GitHub: [@amsc22](https://github.com/amsc22)
- Portfolio: [cedric-dev.netlify.app](https://cedric-dev.netlify.app/)
## Screenshots

![serreconnect-frontend](screenshots/dashboard.jpeg)

![serreconnect-frontend](screenshots/greenhouse-controls.jpeg)
