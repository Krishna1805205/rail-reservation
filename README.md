 Rail Reservation
Smart Railway Reservation & Travel Management System

A modern railway booking platform designed to make train travel faster, smarter, and more convenient.

Rail Reservation is a full-stack railway booking and management application developed using the MERN stack. It provides an integrated platform for train discovery, seat availability, ticket reservations, secure payment processing, and digital ticket generation.

Designed with a modern user interface and modular backend architecture, the application simplifies railway booking operations while providing dedicated functionalities for passengers and administrators.

📌 Table of Contents
Project Overview
Key Features
Technology Stack
System Architecture
Application Workflow
Project Structure
Getting Started
Installation
Environment Configuration
API Documentation
Database Design
Application Screenshots
Deployment
Learning Outcomes
Contributing
License
Author
🌟 Project Overview
What is Rail Reservation?

Rail Reservation is a web-based railway reservation and travel management system designed to provide passengers with a smooth and efficient online booking experience.

Developed using modern web technologies, the platform combines train search, reservation management, seat allocation, payment processing, and ticket generation into one centralized application.

It offers separate functionalities for passengers and administrators, making it possible to manage both travel-related activities and railway operations through a unified interface.

🎯 Project Motivation

Traditional railway booking experiences can involve complicated navigation, outdated interfaces, and reservation processes that are difficult to manage.

Rail Reservation aims to improve this experience by providing:

A modern and intuitive train search interface.
Efficient reservations with segment-based seat allocation.
Integrated payment verification and booking confirmation.
Simulated GPS-based train tracking.
Automated PDF ticket generation.
Centralized passenger booking management.
Administrative tools for managing trains, routes, and reservations.
Responsive interfaces for desktop and mobile devices.
👥 Target Users

1. Passengers

Passengers can use the platform to:

Search trains between railway stations.
Explore available travel classes.
Check seat availability.
Reserve tickets for their journeys.
Complete payment transactions.
Download digital tickets.
View previous and active bookings.
Cancel reservations and access refund workflows.

2. Administrators

Administrators can use the platform to:

Manage train information.
Maintain railway routes and schedules.
Monitor passenger reservations.
Manage booking-related activities.
Access administrative dashboards and analytics.
✨ Key Features

Rail Reservation integrates essential railway booking functionalities into one application.

Module	Features
Authentication	User registration and login using JWT
Password Security	Secure password hashing using bcrypt
Role Management	Role-based access for passengers and administrators
Train Search	Search trains by source, destination, date, and class
Station Search	Autocomplete-based railway station discovery
Seat Management	Segment-based seat allocation
Train Tracking	Simulated GPS-based train movement
Reservation	Create, confirm, and manage train bookings
PDF Tickets	Generate and download digital tickets
Payment Gateway	Mock payment processing with optional Razorpay integration
Booking History	View previous and current reservations
Cancellation	Ticket cancellation and refund management
User Dashboard	Centralized passenger booking information
Admin Dashboard	Train, route, booking, and analytics management
Responsive UI	Mobile-first and adaptive interface
🛠 Technology Stack

The application is developed using a modern JavaScript ecosystem with independent frontend and backend applications.

Frontend Technologies
Technology	Purpose
React.js	Component-based user interface development
Vite	Fast development server and build tooling
Tailwind CSS	Responsive styling and UI design
Lucide React	Interface icons
React Router DOM	Client-side navigation
Axios	Frontend-to-backend API communication
Backend Technologies
Technology	Purpose
Node.js	Server-side JavaScript runtime
Express.js	REST API development and request handling
PDFKit	Dynamic PDF ticket generation
Database Technologies
Technology	Purpose
MongoDB	NoSQL database for application data
Mongoose	Database schema modeling and interaction
Security and Authentication
JWT (JSON Web Token): Authentication and protected API access.
bcrypt.js: Secure password hashing.
Role-Based Authorization: Permission management for different user types.
Deployment and Development Tools
Tool	Purpose
Vercel	Frontend deployment
Render	Backend deployment
MongoDB Atlas	Cloud database hosting
Git	Version control
GitHub	Source code management
VS Code	Development environment
Postman	API testing and debugging
🏗 System Architecture

Rail Reservation follows a modular, layered architecture that separates the frontend, API communication, business operations, external integrations, and database management.

This approach improves code organization, simplifies maintenance, and allows individual application modules to be developed and extended independently.

Architecture Layers

1. Presentation Layer

Built using React.js and Tailwind CSS, this layer handles user interaction, navigation, dashboards, and reusable interface components.

2. API Communication Layer

Axios manages HTTP communication between the frontend and backend, allowing the application to exchange structured JSON data.

3. API and Security Layer

Express.js handles incoming requests, API routing, authentication middleware, authorization, and error handling.

4. Business Logic Layer

Dedicated services manage train searches, reservations, seat allocation, payment verification, and PDF generation.

5. Data Persistence Layer

MongoDB stores user accounts, train information, station details, routes, bookings, and reviews through Mongoose models.

Architecture Diagram
mermaid
flowchart TB
    USER["Passengers / Administrators"]

    subgraph FRONTEND["FRONTEND APPLICATION"]
        REACT["React + Vite"]
        ROUTER["React Router"]
        COMPONENTS["Reusable UI Components"]
        CONTEXT["Authentication / Booking Context"]
        AXIOS["Axios API Client"]

        REACT --> ROUTER
        REACT --> COMPONENTS
        REACT --> CONTEXT
        ROUTER --> COMPONENTS
        COMPONENTS --> AXIOS
        CONTEXT --> AXIOS
    end

    subgraph BACKEND["BACKEND APPLICATION"]
        SERVER["Node.js + Express Server"]
        MIDDLEWARE["Authentication / Authorization"]
        API["REST API Router"]

        subgraph MODULES["APPLICATION MODULES"]
            AUTH["Authentication Module"]
            TRAIN["Train Management Module"]
            BOOK["Reservation Module"]
            SEAT["Seat Allocation Engine"]
            PAYMENT["Payment Module"]
            TRACK["Tracking Module"]
            PDF["Ticket Generation Module"]
        end

        SERVICE["Business Service Layer"]
        MODEL["Mongoose Data Models"]

        SERVER --> MIDDLEWARE
        MIDDLEWARE --> API
        API --> MODULES
        MODULES --> SERVICE
        SERVICE --> MODEL
    end

    subgraph DATABASE["DATABASE LAYER"]
        DB[("MongoDB Database")]
        USERS["Users"]
        STATIONS["Stations"]
        TRAINS["Trains"]
        ROUTES["Routes"]
        BOOKINGS["Bookings"]
        REVIEWS["Reviews"]

        DB --- USERS
        DB --- STATIONS
        DB --- TRAINS
        DB --- ROUTES
        DB --- BOOKINGS
        DB --- REVIEWS
    end

    subgraph EXTERNAL["EXTERNAL INTEGRATIONS"]
        RAZORPAY["Razorpay / Mock Gateway"]
        SMTP["SMTP Email Service"]
    end

    USER --> REACT
    AXIOS <-->|HTTP / JSON| SERVER
    MODEL <--> DB
    PAYMENT <-->|Payment Verification| RAZORPAY
    PDF --> SMTP

🔄 Application Workflow
Passenger Booking Workflow

The reservation process follows a structured sequence from train discovery to ticket generation.

mermaid
flowchart TD
    A["Passenger Registration / Login"]
    B["Search Available Trains"]
    C["Select Train and Travel Class"]
    D["Enter Passenger Information"]
    E["Check Segment Seat Availability"]
    F["Create Pending Booking"]
    G["Initiate Payment"]
    H{"Payment Successful?"}
    I["Verify Payment"]
    J["Allocate Available Seats"]
    K["Confirm Reservation"]
    L["Generate PDF Ticket"]
    M["Display Booking Confirmation"]
    N["Handle Payment Failure"]

    A --> B --> C --> D --> E --> F --> G --> H
    H -->|Yes| I --> J --> K --> L --> M
    H -->|No| N

Segment-Based Seat Allocation

One of the important components of Rail Reservation is its segment-based seat allocation system.

Instead of considering the entire train route as one reservation unit, the system considers individual journey sections between stations.

For example, consider a train operating along this route:

New Delhi → Agra → Bhopal → Nagpur → Bengaluru

A passenger travelling from New Delhi to Bhopal occupies the relevant route segments. Another passenger may reserve the same seat between Bhopal and Bengaluru, provided their journey segments do not overlap.

This approach enables more flexible seat utilization and provides a foundation for realistic railway reservation management.

Administrative Workflow
Administrators authenticate using authorized credentials.
Train information and route details are managed.
Passenger reservations are monitored.
Booking activities are reviewed.
Administrative dashboards provide access to platform information and analytics.
📂 Project Structure

The project is organized into separate frontend and backend applications, with feature-oriented modules for better maintainability.

text
rail-reservation/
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


Note: This is a proposed modular organization. Existing source files may need to be reorganized if the current implementation uses a different folder structure.

🚀 Getting Started

Follow these instructions to download the repository and configure the project on your local machine.

Prerequisites

Make sure you have the following installed:

Node.js and npm.
MongoDB local installation or a MongoDB Atlas account.
Git.
Visual Studio Code or another code editor.
Postman (optional, for API testing).
Step 1: Clone the Repository
bash
git clone https://github.com/Krishna1805205/rail-reservation.git

cd rail-reservation

Step 2: Install Backend Dependencies
bash
cd backend

npm install

Step 3: Install Frontend Dependencies
bash
cd ../frontend

npm install

▶️ Application Setup

Rail Reservation requires two independent development servers to run the complete application.

Start the Backend

Open a terminal and execute:

bash
cd backend

npm run dev


The backend API will run at:

http://localhost:5000

Start the Frontend

Open another terminal window:

bash
cd frontend

npm run dev


The frontend application will be available at:

http://localhost:5173

Once both servers are running, open the frontend URL in your browser to access Rail Reservation.

🔐 Environment Configuration

The backend requires environment variables for database connectivity, authentication, payment processing, and email communication.

Create a .env file inside the backend directory.

env
# Server Configuration
PORT=5000

# MongoDB Configuration
MONGODB_URI=mongodb://127.0.0.1:27017/train_booking

# JWT Authentication
JWT_SECRET=your_super_secret_jwt_key

# Razorpay Configuration (Optional)
RAZORPAY_KEY_ID=optional_live_key
RAZORPAY_KEY_SECRET=optional_live_secret

# SMTP Email Configuration
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password

# Frontend Configuration
FRONTEND_URL=http://localhost:5173

Security Recommendations
Never upload your .env file to GitHub.
Keep database credentials and API secrets confidential.
Use a strong JWT secret.
Configure production environment variables independently.
Use test payment credentials during development.
Perform sensitive payment verification on the backend.
📡 API Documentation

Rail Reservation exposes RESTful API endpoints for authentication, train discovery, and reservation management.

1. Authentication APIs
Method	Endpoint	Description
POST	/api/auth/register	Register a new passenger
POST	/api/auth/login	Authenticate a user and generate JWT
GET	/api/auth/profile	Retrieve the authenticated user's profile
2. Train and Station APIs
Method	Endpoint	Description
GET	/api/trains/search?from=NDLS&to=SBC&date=2026-07-16	Search trains based on journey details
GET	/api/trains/stations/autocomplete?query=Del	Find matching railway stations
GET	/api/trains/:id/route	Retrieve train routes and intermediate stops
3. Booking and Payment APIs
Method	Endpoint	Description
POST	/api/bookings/create	Create a pending reservation
POST	/api/bookings/verify	Verify payment and confirm seat allocation
GET	/api/bookings/history	Retrieve passenger booking history
GET	/api/bookings/:id/download	Download the generated PDF ticket
POST	/api/bookings/:id/cancel	Cancel a reservation and initiate refund processing

API Security: Protected endpoints require a valid JWT authentication token. Payment verification must be completed on the backend before a booking is confirmed.

🗄 Database Design

MongoDB serves as the primary data storage system. Mongoose provides structured schemas and manages interactions between application services and database collections.

Database Collections
Collection	Important Fields	Description
Users	_id, name, email, password, phone, role, savedTravellers	Stores passenger and administrator details
Stations	_id, code, name, state, zone	Maintains railway station information
Trains	_id, trainNumber, name, source, destination, classes, baseFare, runsOn	Stores train information and operating schedules
Routes	_id, train, stops	Maintains train routes and intermediate stops
Bookings	_id, user, train, pnr, date, seatClass, passengers, totalFare, status, paymentId	Stores reservation and payment details
Reviews	_id, user, train, rating, comment	Stores passenger feedback and ratings
Database Relationships
A single user can maintain multiple reservations.
A train can contain multiple route stops.
Each route is associated with a particular train.
Every booking references its corresponding passenger and train.
Reviews connect users with the trains they have evaluated.
Route Stop Information

The stops array within the Routes collection contains:

Station reference.
Arrival time.
Departure time.
Distance covered in kilometers.
Journey day number.

This structure supports multi-station journeys and provides the route information required for segment-based seat allocation.

📸 Application Screenshots

The following screenshots demonstrate the major interfaces and functionalities of Rail Reservation.

1. Landing Page

The homepage introduces the platform and provides access to its primary railway booking features.

!Landing Page

2. Train Search Results

Displays available trains and allows passengers to explore suitable travel options.

!Train Search Results

3. Secure Checkout and Payment

The payment interface manages the checkout process and payment-related interactions.

!Payment Checkout

4. Passenger Dashboard

Provides access to booking details, reservation history, and passenger-related information.

!Passenger Dashboard

5. Live Train Tracking

Visualizes simulated train movement and journey progress.

!Train Tracking

6. PDF Ticket Generation

Displays the downloadable digital ticket generated after successful booking confirmation.

!Generated Railway Ticket

Replace the sample screenshot files with actual application screenshots before publishing the repository.

☁️ Deployment

Rail Reservation is designed to use independent hosting services for its frontend, backend, and database.

Deployment Platforms
Application Component	Platform
Frontend	Vercel
Backend	Render
Database	MongoDB Atlas
Frontend Deployment – Vercel
Connect the GitHub repository to Vercel.
Select the frontend directory as the project root.
Configure the production API endpoint.
Set the required frontend environment variables.
Build and deploy the React application.
Backend Deployment – Render
Connect the GitHub repository to Render.
Configure the backend directory as the application root.
Set the appropriate build and start commands.
Configure backend environment variables.
Connect the backend to MongoDB Atlas.
Configure the production frontend URL and CORS settings.
Database Deployment – MongoDB Atlas
Create a MongoDB Atlas cluster.
Configure database access credentials.
Set appropriate network access permissions.
Copy the database connection string.
Add the connection string to the backend environment variables.

For complete deployment instructions, refer to:

deployment_guide.md

🎓 Learning Outcomes

Developing Rail Reservation provided practical experience in full-stack development and real-world software engineering concepts.

The major learning areas include:

1. Advanced Reservation Logic

Understanding how seat availability changes across different journey segments and implementing structured reservation workflows.

2. Authentication and Authorization

Implementing JWT authentication, password hashing, protected routes, and role-based permissions.

3. Payment Gateway Integration

Understanding payment processing workflows, server-side verification, and simulated payment gateway integration.

4. Database Architecture

Designing MongoDB collections and managing relationships between passengers, trains, stations, routes, and reservations.

5. REST API Development

Building structured backend endpoints using Node.js and Express.js.

6. Dynamic PDF Generation

Generating downloadable railway tickets using PDFKit and backend document processing.

7. Modern Frontend Development

Developing reusable React components, managing application state, and building responsive interfaces with Tailwind CSS.

8. Cloud Deployment

Deploying frontend and backend applications independently while integrating a cloud-hosted MongoDB database.

🤝 Contributing

Contributions and suggestions are always welcome!

Developers interested in improving Rail Reservation can contribute by following these steps:

Fork the repository.
Clone your fork locally.
Create a new branch for your feature or bug fix.
Make the required changes.
Test your implementation.
Commit your changes with a descriptive message.
Push the branch to your GitHub repository.
Open a Pull Request for review.
Contribution Commands
bash
# Create a feature branch
git checkout -b feature/your-feature-name

# Stage your changes
git add .

# Commit your work
git commit -m "Add your feature description"

# Push the branch
git push origin feature/your-feature-name


Every meaningful improvement, bug report, and feature suggestion is appreciated.

📄 License

This project is intended to be distributed under the MIT License.

Include a LICENSE file containing the appropriate MIT License terms in the repository before publishing it under that license.

👨‍💻 Author

Krishna

Full-Stack Developer | MERN Stack Developer

Developed Rail Reservation – Smart Railway Reservation & Travel Management System with a focus on modern web technologies, intuitive user experience, secure authentication, and efficient railway reservation management.

GitHub Profile: @Krishna1805205
Project Repository: Rail Reservation
⭐ Support the Project

If you find Rail Reservation interesting or useful, consider giving the repository a ⭐ on GitHub.

Your support and feedback are always appreciated!

Rail Reservation – Making railway journeys simpler, smarter, and more accessible. 🚆
