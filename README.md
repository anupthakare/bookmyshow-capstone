# BookMyShow Capstone Project

A full-stack movie ticket booking and theatre management web application built with the MERN stack (**MongoDB**, **Express.js**, **React 18**, and **Node.js**). The platform supports three user roles—**Customers**, **Theatre Partners**, and **Administrators**—with interactive 120-seat auditorium selection, Stripe PaymentIntents checkout, and automated HTML email notifications.

---

## Features

### Customer (`user`)
- **Authentication & Recovery**: Register, log in with JWT-based sessions (1-day expiry), and reset forgotten passwords using a 5-minute email OTP.
- **Movie Discovery**: Browse all listed movies and filter by title on the Home page.
- **Showtime Lookup**: Select a movie and date to view active partner theatres and scheduled showtimes.
- **Interactive Seat Selection**: Pick seats on a 12×10 (120-seat) auditorium grid with real-time occupied seat indicators.
- **Stripe Checkout & E-Tickets**: Complete payments via Stripe and receive an HTML booking confirmation email (`ticketTemplate.html`), plus view booking history under `/profile`.

### Theatre Partner (`partner`)
- **Theatre Management**: Add, edit, and delete owned theatres and track Admin approval status (`isActive`).
- **Show Scheduling**: Create, update, and delete movie shows with date, time, ticket price, and seat capacity.

### Administrator (`admin`)
- **Movie Catalog CRUD**: Add, edit, and delete movies (title, description, duration, poster URL, release date, genre, language).
- **Theatre Approval**: Review all registered theatres and approve or block them by toggling `isActive`.

> **Note:** Public registration (`/register`) assigns the `user` role by default for security. `partner` and `admin` roles are assigned directly in the MongoDB `users` collection.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend (`client/`)** | React 18, React Router DOM v6, Redux Toolkit, Ant Design 5, Axios, Moment.js, React-Stripe-Checkout |
| **Backend (`server/`)** | Node.js, Express.js, Mongoose ODM, MongoDB, JSON Web Token (JWT), Bcrypt, Stripe SDK, Nodemailer |
| **Security Middleware** | Helmet, Express-Rate-Limit, Express-Mongo-Sanitize, CORS |
| **Deployment** | Single Render Web Service via [bookmyshow-deploy](https://github.com/anupthakare/bookmyshow-deploy) |

---

## Project Structure

```text
bookmyshow-capstone/
├── client/                     # React 18 Single Page Application
│   ├── public/
│   └── src/
│       ├── api/                # Axios modules (user, movie, theatre, show, bookings)
│       ├── components/         # ProtectedRoute, SingleMovie, BookShow
│       ├── pages/
│       │   ├── Admin/          # Admin, MovieList, MovieForm, DeleteMovieModal, TheatresTable
│       │   ├── Partner/        # Partner, TheatreList, TheatreFormModal, ShowModal
│       │   ├── Profile/        # Profile, Bookings
│       │   └── ...             # Home, Login, Register, Forget, Reset
│       ├── redux/              # Redux Toolkit store, userSlice, loaderSlice
│       └── utils/              # Role constants
└── server/                     # Node.js + Express REST API
    ├── config/                 # MongoDB connection (db.js)
    ├── controllers/            # userController, movieController, theatreController, showController
    ├── middlewares/            # authMiddleware (JWT verification)
    ├── models/                 # Mongoose schemas (User, Movie, Theatre, Show, Booking)
    ├── routes/                 # userRoutes, movieRoutes, theatreRoutes, showRoutes, bookingRoutes
    └── utils/                  # Nodemailer emailHelper & HTML templates (otp.html, ticketTemplate.html)
```

---

## API Endpoints

| Route Group | Method & Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| **Users** | `POST /api/user/register` | Public | Register a new user (Bcrypt hashed password) |
| **Users** | `POST /api/user/login` | Public | Authenticate user and return 1-day JWT |
| **Users** | `GET /api/user/get-current-user` | JWT | Fetch authenticated user profile |
| **Users** | `PATCH /api/user/forgot-password` | Public | Generate and email 5-minute OTP |
| **Users** | `PATCH /api/user/reset-password` | Public | Verify OTP and update password |
| **Movies** | `GET /api/movie/get-all` | Public | Fetch all movies |
| **Movies** | `GET /api/movie/get/:id` | Public | Fetch single movie by ID |
| **Movies** | `POST /api/movie/add` | Admin UI | Add a new movie |
| **Movies** | `PUT /api/movie/update` | Admin UI | Update movie details |
| **Movies** | `PUT /api/movie/delete` | Admin UI | Delete a movie |
| **Theatres** | `GET /api/theatre/get-all` | Admin UI | Fetch all theatres with owner info |
| **Theatres** | `POST /api/theatre/add` | Partner UI | Register a new theatre (`isActive: false`) |
| **Theatres** | `POST /api/theatre/get-all-theatre-by-owner` | Partner UI | Fetch theatres owned by a partner |
| **Theatres** | `PUT /api/theatre/update` | Admin/Partner | Update theatre or toggle approval status |
| **Theatres** | `PUT /api/theatre/delete` | Partner UI | Delete a theatre |
| **Shows** | `POST /api/show/add` | Partner UI | Schedule a new show |
| **Shows** | `POST /api/show/get-all-shows-by-theatre` | Partner UI | List shows for a theatre |
| **Shows** | `PUT /api/show/update` | Partner UI | Update show details |
| **Shows** | `PUT /api/show/delete` | Partner UI | Delete a show |
| **Shows** | `POST /api/show/get-all-theatres-by-movie` | Public | Get theatres and shows for a movie & date |
| **Shows** | `POST /api/show/get-show-by-id` | Public | Get show details with movie & theatre |
| **Bookings** | `POST /api/booking/make-payment` | JWT | Create Stripe Customer & PaymentIntent |
| **Bookings** | `POST /api/booking/book-show` | JWT | Persist booking, update `bookedSeats`, send e-ticket |
| **Bookings** | `GET /api/booking/all-booking-by-user` | JWT | Fetch booking history for the logged-in user |

---

## Getting Started (Local Development)

### Prerequisites
- Node.js (v18+ recommended) and npm
- MongoDB Atlas URI or local MongoDB instance
- Stripe test API keys
- Gmail account with App Password for Nodemailer SMTP

### 1. Clone the Repository

```bash
git clone https://github.com/anupthakare/bookmyshow-capstone.git
cd bookmyshow-capstone
```

### 2. Configure Backend (`server/.env`)

Create a `.env` file inside `server/`:

```env
PORT=8082
DB_URL=your_mongodb_connection_string
JWT_SECRET_KEY=your_jwt_secret
STRIPE_SECRET_KEY=your_stripe_secret_key
MAIL_USER=your_gmail_address
MAIL_PASSWORD=your_gmail_app_password
```

Install dependencies and start the server:

```bash
cd server
npm install
node app.js
```

### 3. Start Frontend (`client/`)

In a new terminal:

```bash
cd client
npm install
npm start
```

The React app runs on `http://localhost:3000` and communicates with the Express API on `http://localhost:8082`.

---

## Deployment

Production is deployed as a **single Render Web Service** using the companion deployment repository: [anupthakare/bookmyshow-deploy](https://github.com/anupthakare/bookmyshow-deploy). Express serves the compiled React build (`client/build`) alongside the `/api/*` endpoints from the same origin, while `app.use(cors())` supports cross-origin requests during local development.

**Note:** The live Render URL along with `user`, `partner`, and `admin` demo credentials can be shared on request. Public registration (`/register`) assigns the `user` role by default for security. `partner` and `admin` roles are assigned directly in the MongoDB `users` collection.
