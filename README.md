CivicEase – Smart City Service Management Platform

CivicEase is a full-stack MERN application designed to streamline civic service management. It enables citizens to raise requests for public services and allows administrators to efficiently track, manage, and resolve them.

Key Highlights

* Role-Based Access: Dedicated dashboards for Admin, Staff, and Citizen roles.
* End-to-End Service Request Flow: Citizens can create requests, and admins can assign staff for resolution.
* Real-Time Status Updates: Track requests from submission to completion.
* Admin Dashboard: Insights on pending, ongoing, and resolved cases.
* Secure Authentication: Powered by JWT and bcrypt.
* Modern UI: Built with React and TailwindCSS for responsive and accessible design.

Tech Stack

Frontend: React.js, TailwindCSS
Backend: Node.js, Express.js
Database: MongoDB (Mongoose)
Authentication: JWT & bcrypt
Security: CORS, Helmet, Rate Limiting, NoSQL Injection Protection

Getting Started

1. Prerequisites

   * Node.js (v14 or later)
   * MongoDB (local or cloud)
   * npm or yarn

2. Installation

Clone the repository:
git clone [https://github.com/yourusername/CivicEase.git](https://github.com/yourusername/CivicEase.git)
cd CivicEase

Install dependencies:

Backend:
cd backend
npm install

Frontend:
cd ../client
npm install

Configure environment variables:
In backend directory:
cp .env.example .env
Update .env with your MongoDB URI, JWT secret, etc.

3. Running the Application

Backend:
cd backend
npm run dev

Frontend:
cd client
npm start

Deployment Guide

Backend:

* Configure environment variables:
  NODE\_ENV = production
  MONGO\_URI = your MongoDB connection string
  JWT\_SECRET = strong random key
  PORT = 5001 or your choice
  ALLOWED\_ORIGINS = frontend domain(s)

cd backend
npm install --production
npm start

Frontend:

* Create .env.production with:
  REACT\_APP\_API\_URL=[https://your-api-domain.com/api](https://your-api-domain.com/api)

Build:
cd client
npm run build

Deploy the /build folder to your hosting service.

Security Measures

* Encrypted passwords using bcrypt
* JWT-based authentication and authorization
* Rate limiting to prevent abuse
* Protection against XSS and NoSQL Injection
* Configurable CORS policy
* Secure HTTP headers via Helmet

API Overview

Auth:
POST /api/auth/signup → Create account
POST /api/auth/login → Log in

Services:
GET /api/services → List services
POST /api/services → Add service (Admin)
PUT /api/services/\:id → Update service (Admin)
DELETE /api/services/\:id → Remove service (Admin)

Service Requests:
GET /api/service-requests → Get user's requests
POST /api/service-requests → Create request
PATCH /api/service-requests/\:id → Update request status

Admin Tools:
GET /api/admin/stats → View system stats
GET /api/admin/users/staff → List staff
PATCH /api/admin/service-requests/\:id/assign → Assign staff
PATCH /api/admin/service-requests/\:id/status → Change request status

Contribution

If you’d like to improve CivicEase:

1. Fork the repository
2. Create a feature branch
3. Commit and push your changes
4. Submit a pull request

License

Licensed under the MIT License – feel free to modify and use.

