 Rail Yatra – Smart Railway Reservation & Travel Management System

A modern railway booking platform designed to make train travel faster, smarter, and more convenient.

Rail Yatra is a full-stack railway reservation application that combines an intuitive user interface with efficient backend services to simplify the entire train booking journey. From discovering trains and checking seat availability to completing payments and downloading tickets, everything is managed through one integrated platform.

📌 Table of Contents
Project Overview
Key Highlights
Technology Stack
System Architecture
Directory Organization
Getting Started
Application Setup
Configuration
REST API Reference
Database Design
Application Screens
Hosting and Deployment
Key Learning Experiences
Contribution Guidelines
License
Project Author
 Project Overview
What is Rail Yatra?

Rail Yatra is a web-based railway reservation and management solution developed using the MERN stack. It aims to transform conventional train booking into a smooth digital experience through modern design, simplified navigation, and automated reservation workflows.

The application provides separate experiences for passengers and administrators, allowing users to manage their journeys while giving administrators the ability to oversee railway operations.

The Motivation Behind the Project

Many existing railway booking experiences involve complicated navigation, outdated interfaces, and booking processes that can be difficult to understand.

Rail Yatra addresses these challenges by introducing:

A clean and user-friendly train discovery interface.
A structured reservation process with segment-level seat management.
Integrated payment verification and booking confirmation.
Train movement visualization through GPS-based simulation.
Digital tickets generated in downloadable PDF format.
Centralized booking and administrative management.
Intended Users

1. Passengers

Individuals who want to explore train schedules, compare travel options, reserve seats, make payments, and maintain their travel records.

2. Administrators

Authorized personnel who need to maintain train information, manage railway routes, monitor reservations, and access platform-level analytics.

 Key Highlights

Rail Yatra brings together several essential railway management capabilities.

Module	Functionality
Authentication	Secure registration and login using JWT
Password Security	Password encryption using bcrypt
User Permissions	Role-based authorization for passengers and administrators
Train Discovery	Search trains using source, destination, travel date, and class
Seat Management	Segment-oriented seat allocation system
Train Monitoring	Simulated GPS-based train tracking
Reservation	Create, confirm, and manage train bookings
Digital Tickets	Generate and download PDF tickets
Payment Processing	Mock payment workflow with optional Razorpay integration
Booking Records	Access previous and current reservations
Cancellation	Manage cancellations and refund processing
Station Search	Autocomplete support for railway stations
Responsive Interface	Mobile-friendly and adaptive layouts
🛠 Technology Stack

The project uses a modern JavaScript-based technology ecosystem.

Frontend Technologies
React.js – Component-driven frontend development.
Vite – Fast development environment and build tooling.
Tailwind CSS – Utility-first styling and responsive layouts.
Lucide React – Consistent interface icons.
React Router DOM – Navigation and route management.
Axios – Communication between frontend and backend APIs.
Backend Technologies
Node.js – JavaScript runtime for server-side execution.
Express.js – REST API development and request handling.
PDFKit – Dynamic PDF ticket creation.
Database Layer
MongoDB – NoSQL database for application data.
Mongoose – Schema modeling and database interaction.
Security and Authentication
JWT (JSON Web Token) – User authentication and protected API access.
bcrypt.js – Secure password hashing.
Role-Based Authorization – Access control based on user roles.
Deployment and Development Tools
Vercel – Frontend hosting.
Render – Backend application hosting.
MongoDB Atlas – Cloud database hosting.
Git & GitHub – Version control and repository management.
VS Code – Development environment.
Postman – API testing and debugging.
🏗 System Architecture

Rail Yatra follows a modular, layered architecture in which the frontend, backend services, business logic, and database are maintained as separate responsibilities.

Architecture Overview

The application is divided into five major layers:

Presentation Layer: React-based interface through which passengers and administrators interact with the system.
Communication Layer: Axios-based HTTP requests that connect the frontend with backend endpoints.
Application Layer: Express routes, authentication middleware, and request validation.
Business Logic Layer: Controllers and service modules responsible for reservations, payments, seat allocation, and ticket generation.
Persistence Layer: MongoDB collections managed through Mongoose models.
Architecture Diagram
mermaid
flowchart TB
    U["Passengers / Administrators"]

    subgraph CLIENT["Frontend Application - React + Vite"]
        UI["Pages and User Interface"]
        COMP["Reusable Components"]
        CTX["Authentication and Booking Context"]
        ROUTER["React Router"]
        HTTP["Axios API Client"]

        UI --> COMP
        UI --> CTX
        UI --> ROUTER
        COMP --> HTTP
        CTX --> HTTP
    end

    subgraph SERVER["Backend Application - Node.js + Express"]
        API["REST API Entry Point"]
        MW["Authentication and Validation Middleware"]

        subgraph CORE["Business Services"]
            AUTH["Authentication Service"]
            TRAIN["Train and Route Service"]
            BOOK["Reservation Service"]
            SEAT["Seat Allocation Service"]
            PAY["Payment Service"]
            TICKET["PDF Ticket Service"]
            TRACK["Train Tracking Service"]
        end

        CTRL["Controllers and Response Handlers"]
        MODEL["Mongoose Data Models"]

        API --> MW
        MW --> CTRL
        CTRL --> AUTH
        CTRL --> TRAIN
        CTRL --> BOOK
        BOOK --> SEAT
        BOOK --> PAY
        BOOK --> TICKET
        TRAIN --> TRACK
        AUTH --> MODEL
        TRAIN --> MODEL
        BOOK --> MODEL
    end

    subgraph STORAGE["Data Storage"]
        DB[("MongoDB Database")]
        USERS["Users"]
        TRAINS["Trains and Routes"]
        STATIONS["Stations"]
        BOOKINGS["Bookings"]
        REVIEWS["Reviews"]

        DB --- USERS
        DB --- TRAINS
        DB --- STATIONS
        DB --- BOOKINGS
        DB --- REVIEWS
    end

    PAYMENT["Razorpay / Mock Payment Gateway"]
    EMAIL["SMTP Email Service"]

    U --> UI
    HTTP <-->|HTTP / JSON| API
    MODEL <--> DB
    PAY <-->|Payment Verification| PAYMENT
    TICKET --> EMAIL

Application Workflow

Passenger Booking Flow

A passenger creates an account or signs in.
The frontend sends a train search request to the backend.
The backend retrieves matching trains and their route information.
The passenger selects a train, travel date, and preferred class.
The reservation service creates a pending booking.
The payment service handles payment processing and verification.
After successful verification, the seat allocation service confirms the reservation.
The system generates a PDF ticket containing the booking information.
The passenger can access the confirmed reservation through the dashboard.

Administrative Workflow

Administrators authenticate using authorized credentials.
They manage train and route information.
They monitor booking activity.
They oversee platform operations and available analytics.
 Directory Organization

The codebase is arranged into independent frontend and backend applications to simplify development, testing, and maintenance.

text
rail-yatra/
│
├── frontend/
│   │
│   ├── public/
│   │   └── assets/
│   │
│   ├── src/
│   │   ├── assets/
│   │   │   ├── images/
│   │   │   └── icons/
│   │   │
│   │   ├── components/
│   │   │   ├── common/
│   │   │   ├── navigation/
│   │   │   ├── trains/
│   │   │   └── bookings/
│   │   │
│   │   ├── pages/
│   │   │   ├── Home/
│   │   │   ├── Authentication/
│   │   │   ├── TrainSearch/
│   │   │   ├── Reservation/
│   │   │   ├── Dashboard/
│   │   │   └── Administration/
│   │   │
│   │   ├── context/
│   │   │   ├── AuthContext.jsx
│   │   │   └── BookingContext.jsx
│   │   │
│   │   ├── services/
│   │   │   └── api.js
│   │   │
│   │   ├── routes/
│   │   │   └── AppRoutes.jsx
│   │   │
│   │   ├── App.jsx
│   │   └── index.css
│   │
│   ├── package.json
│   ├── vite.config.js
│   └── tailwind.config.js
│
├── backend/
│   │
│   ├── src/
│   │   ├── bootstrap/
│   │   │   └── server.js
│   │   │
│   │   ├── config/
│   │   │   ├── database.js
│   │   │   └── environment.js
│   │   │
│   │   ├── modules/
│   │   │   ├── authentication/
│   │   │   │   ├── auth.controller.js
│   │   │   │   ├── auth.routes.js
│   │   │   │   └── auth.service.js
│   │   │   │
│   │   │   ├── trains/
│   │   │   │   ├── train.controller.js
│   │   │   │   ├── train.routes.js
│   │   │   │   └── train.service.js
│   │   │   │
│   │   │   ├── reservations/
│   │   │   │   ├── booking.controller.js
│   │   │   │   ├── booking.routes.js
│   │   │   │   └── booking.service.js
│   │   │   │
│   │   │   ├── payments/
│   │   │   │   └── payment.service.js
│   │   │   │
│   │   │   └── tracking/
│   │   │       └── tracking.service.js
│   │   │
│   │   ├── database/
│   │   │   └── models/
│   │   │       ├── User.js
│   │   │       ├── Train.js
│   │   │       ├── Station.js
│   │   │       ├── Route.js
│   │   │       ├── Booking.js
│   │   │       └── Review.js
│   │   │
│   │   ├── middleware/
│   │   │   ├── authenticate.js
│   │   │   ├── authorize.js
│   │   │   └── errorHandler.js
│   │   │
│   │   ├── integrations/
│   │   │   ├── razorpay.js
│   │   │   └── mailer.js
│   │   │
│   │   ├── utilities/
│   │   │   ├── pdfGenerator.js
│   │   │   └── helpers.js
│   │   │
│   │   └── index.js
│   │
│   ├── scripts/
│   │   └── seedDatabase.js
│   │
│   ├── package.json
│   └── .env.example
│
├── docs/
│   ├── landing.png
│   ├── search.png
│   ├── checkout.png
│   ├── dashboard.png
│   ├── tracker.png
│   └── ticket.png
│
├── deployment_guide.md
├── .gitignore
└── README.md


Note: This is a proposed modular organization for documentation. Existing source files may need to be reorganized to match this structure.

 Getting Started

Follow the instructions below to download and configure the application locally.

Prerequisites

Make sure the following software is available:

Node.js and npm.
MongoDB installed locally or a MongoDB Atlas account.
Git.
A code editor such as Visual Studio Code.
Postman (optional, for API testing).
Step 1: Clone the Repository
bash
git clone https://github.com/yourusername/rail-yatra.git

cd rail-yatra

Step 2: Install Backend Packages
bash
cd backend
npm install

Step 3: Install Frontend Packages
bash
cd ../frontend
npm install

 Application Setup

Rail Yatra runs as two separate development processes: one for the API server and another for the React application.

Launch the Backend

Open a terminal and execute:

bash
cd backend
npm run dev


The backend server will be accessible at:

http://localhost:5000

Launch the Frontend

Open another terminal:

bash
cd frontend
npm run dev


The frontend development server will start at:

http://localhost:5173

Once both services are running, open the frontend URL in your browser to access Rail Yatra.

 Configuration

The backend requires environment-specific configuration values to connect to the database, authenticate users, and communicate with external services.

Create a .env file inside the backend directory.

env
# Application Settings
PORT=5000

# Database Connection
MONGODB_URI=mongodb://127.0.0.1:27017/train_booking

# Authentication
JWT_SECRET=your_super_secret_jwt_key

# Payment Provider (Optional)
RAZORPAY_KEY_ID=optional_live_key
RAZORPAY_KEY_SECRET=optional_live_secret

# Email Configuration
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password

# Frontend Origin
FRONTEND_URL=http://localhost:5173


Important Security Practices

Keep the .env file private.
Never commit authentication secrets or payment credentials to GitHub.
Use strong JWT secrets.
Configure production environment variables separately.
Use test credentials while developing payment functionality.
📡 REST API Reference

The backend exposes RESTful endpoints for authentication, train discovery, and reservation management.

1. Authentication Endpoints
Method	Endpoint	Purpose
POST	/api/auth/register	Create a passenger account
POST	/api/auth/login	Verify credentials and issue JWT
GET	/api/auth/profile	Retrieve authenticated user information
2. Train and Station Endpoints
Method	Endpoint	Purpose
GET	/api/trains/search?from=NDLS&to=SBC&date=2026-07-16	Find trains for a journey
GET	/api/trains/stations/autocomplete?query=Del	Retrieve matching stations
GET	/api/trains/:id/route	View stops along a train route
3. Reservation and Payment Endpoints
Method	Endpoint	Purpose
POST	/api/bookings/create	Initiate a pending reservation
POST	/api/bookings/verify	Verify payment and confirm seat allocation
GET	/api/bookings/history	Retrieve passenger booking records
GET	/api/bookings/:id/download	Download the reservation PDF
POST	/api/bookings/:id/cancel	Request cancellation and refund processing

Note: Protected endpoints require a valid JWT authentication token. Payment verification should be performed on the backend before confirming a reservation.

🗄 Database Design

MongoDB is used to maintain the application's persistent information. Mongoose models define the structure and relationships between the different collections.

Collection Overview
Collection	Important Fields	Responsibility
Users	_id, name, email, password, phone, role, savedTravellers	Passenger and administrator accounts
Stations	_id, code, name, state, zone	Railway station information
Trains	_id, trainNumber, name, source, destination, classes, baseFare, runsOn	Train details and schedules
Routes	_id, train, stops	Train route and intermediate station details
Bookings	_id, user, train, pnr, date, seatClass, passengers, totalFare, status, paymentId	Reservation and payment records
Reviews	_id, user, train, rating, comment	Passenger feedback and ratings
Database Relationships
A user can create multiple bookings.
A train can have multiple route stops.
Each route belongs to a particular train.
A booking references the passenger and selected train.
Reviews connect passengers with the trains they evaluate.
Route Information Structure

Each route's stops array contains:

Station reference.
Arrival time.
Departure time.
Distance covered in kilometers.
Day number of the journey.

This structure supports multi-stop journeys and provides the information needed for segment-based seat allocation.

📸 Application Screens

The following images demonstrate the major interfaces and workflows of Rail Yatra.

1. Landing Page

The homepage introduces the railway booking platform and provides access to its primary features.

!Rail Yatra Landing Page

2. Train Search Results

Passengers can explore available trains and compare journey options.

!Train Search Results

3. Payment and Checkout

The checkout interface manages the reservation payment process.

!Payment Checkout

4. Passenger Dashboard

A centralized space for accessing booking information and travel history.

!Passenger Dashboard

5. Train Tracking Interface

Displays simulated train movement and journey progress.

!Train Tracking

6. Digital Ticket

Provides downloadable PDF documentation for confirmed reservations.

!Generated Railway Ticket

Replace these sample image paths with actual screenshots from your application.

☁️ Hosting and Deployment

Rail Yatra uses cloud-based services to host its frontend, backend, and database independently.

Component	Hosting Platform
React Frontend	Vercel
Express Backend	Render
Database	MongoDB Atlas
Deployment Process

Frontend Deployment

Connect the GitHub repository to Vercel.
Select the frontend directory as the project root.
Configure the production API URL.
Build and deploy the React application.

Backend Deployment

Deploy the backend application through Render.
Configure the required environment variables.
Set the production frontend URL.
Connect the backend to MongoDB Atlas.

Database Deployment

Create a MongoDB Atlas cluster.
Configure database access credentials.
Set the appropriate network access rules.
Add the Atlas connection string to the backend environment.

For detailed deployment instructions, refer to deployment_guide.md.

🎓 Key Learning Experiences

Developing Rail Yatra provided practical exposure to full-stack development and real-world application workflows.

The major concepts explored during development include:

Advanced Reservation Logic: Understanding how seat availability changes across different journey segments.
Authentication and Authorization: Implementing JWT-based login, password hashing, and role-specific access.
Payment Integration: Understanding payment workflows, verification, and simulated gateway operations.
Database Modeling: Designing MongoDB collections and relationships for railway reservation data.
REST API Development: Creating structured endpoints using Express.js and Node.js.
Dynamic Document Generation: Producing downloadable PDF tickets using PDFKit.
Modern Frontend Development: Building reusable React components and responsive interfaces with Tailwind CSS.
Cloud Deployment: Hosting frontend and backend services independently and connecting them to a cloud database.
 Contribution Guidelines

We welcome developers who want to improve Rail Yatra and contribute new ideas.

If you are interested in contributing:

Fork the repository.
Create a separate branch for your changes.
Implement your feature or bug fix.
Test your modifications locally.
Commit your changes with a meaningful message.
Push the branch to your fork.
Submit a Pull Request describing your contribution.
bash
git checkout -b feature/your-feature-name

git add .

git commit -m "Add your feature description"

git push origin feature/your-feature-name


All constructive contributions, improvements, and suggestions are appreciated.

 License

This project can be distributed under the MIT License.

Add a LICENSE file containing the appropriate license terms to the repository before publishing it under that license.

 Project Author

Rail Yatra – Railway Reservation and Management System

Developed as a full-stack web development project with a focus on modern user experience, efficient reservation management, secure authentication, and scalable application design.

Repository: https://github.com/yourusername/rail-yatra

 If you find Rail Yatra interesting, consider giving the repository a star and sharing your feedback!

Making railway reservations simpler, smarter, and more accessible – one journey at a time. 🚆
