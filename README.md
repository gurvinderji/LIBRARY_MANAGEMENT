# Library Management System

A full-stack MERN application for managing library operations with role-based access control, automated notifications, and fine calculation system.

## Features

### User Features

- User registration with email OTP verification
- Secure login/logout with JWT authentication
- Browse book catalog with real-time availability
- Borrow and return books
- View borrowing history with due dates
- Personal dashboard with borrowing statistics
- Profile management with avatar upload
- Password reset functionality

### Admin Features

- Complete book inventory management (Add/Edit/Delete)
- User management and admin creation
- View all borrowing records
- Analytics dashboard with data visualizations
- Monitor overdue books and fines
- Track book availability in real-time

### Automated Services

- Scheduled email notifications for overdue books (24 hours after due date)
- Automatic cleanup of unverified accounts
- Fine calculation system (10 cents per hour overdue)
- One-time notification system to prevent spam

## Tech Stack

### Backend

- **Runtime:** Node.js with Express.js
- **Database:** MongoDB with Mongoose ODM
- **Authentication:** JWT with bcrypt password hashing
- **File Upload:** Cloudinary for image storage
- **Email Service:** Nodemailer
- **Task Scheduler:** Node-cron
- **Security:** CORS, cookie-parser, crypto

### Frontend

- **Framework:** React 18 with Vite
- **State Management:** Redux Toolkit
- **Routing:** React Router DOM v7
- **Styling:** Tailwind CSS
- **Charts:** Chart.js with react-chartjs-2
- **HTTP Client:** Axios
- **UI Components:** Lucide-react, React Icons
- **Notifications:** React Toastify

## Project Structure

```
├── backend/
│   ├── config/           # Environment configuration
│   ├── controllers/      # Request handlers
│   ├── database/         # Database connection
│   ├── middlewares/      # Custom middleware
│   ├── models/          # Mongoose schemas
│   ├── routes/          # API routes
│   ├── services/        # Background services
│   ├── utils/           # Helper functions
│   ├── app.js           # Express app setup
│   └── server.js        # Server entry point
│
└── frontend/
    ├── public/          # Static assets
    ├── src/
    │   ├── assets/      # Images and media
    │   ├── components/  # React components
    │   ├── layout/      # Layout components
    │   ├── pages/       # Page components
    │   ├── popups/      # Modal components
    │   └── store/       # Redux store and slices
    ├── App.jsx          # Main app component
    └── main.jsx         # React entry point
```

## Installation

### Prerequisites

- Node.js (v16 or higher)
- MongoDB (local or Atlas)
- Cloudinary account
- Email service credentials (Gmail/SMTP)

### Backend Setup

1. Navigate to backend directory:

```bash
cd backend
```

2. Install dependencies:

```bash
npm install
```

3. Create `config/config.env` file with required environment variables (see Configuration section)

4. Start the server:

```bash
# Development mode
npm run dev

# Production mode
npm start
```

The backend will run on the configured PORT (default: 4000)

### Frontend Setup

1. Navigate to frontend directory:

```bash
cd frontend
```

2. Install dependencies:

```bash
npm install
```

3. Update API endpoint in axios configuration if needed

4. Start the development server:

```bash
npm run dev
```

The frontend will run on http://localhost:5173

## API Endpoints

### Authentication Routes (`/api/v1/auth`)

- `POST /register` - Register new user
- `POST /otp-verification` - Verify OTP
- `POST /login` - User login
- `GET /logout` - User logout (Protected)
- `GET /me` - Get current user (Protected)
- `POST /password/forgot` - Request password reset
- `PUT /password/reset/:token` - Reset password
- `PUT /password/update` - Update password (Protected)

### Book Routes (`/api/v1/book`)

- `POST /admin/add` - Add new book (Admin only)
- `GET /all` - Get all books (Protected)
- `DELETE /admin/delete/:id` - Delete book (Admin only)

### Borrow Routes (`/api/v1/borrow`)

- `POST /borrow/:bookId` - Borrow a book (Protected)
- `GET /all` - Get all borrowed books (Admin only)
- `GET /my-borrowed-books` - Get user's borrowed books (Protected)
- `PUT /return/:bookId` - Return a book (Protected)

### User Routes (`/api/v1/user`)

- `GET /all` - Get all users (Admin only)
- `POST /admin/new` - Create new admin (Admin only)

## Database Models

### User Model

- Name, email, password (hashed)
- Role (Admin/User)
- Account verification status
- Borrowed books array with return status
- Avatar (Cloudinary URL)
- Verification codes and password reset tokens

### Book Model

- Title, author, description
- Price, quantity, availability status
- Timestamps for creation and updates

### Borrow Model

- User reference (ID, name, email)
- Book reference
- Borrow date, due date, return date
- Fine amount (calculated on return)
- Notification status

## Key Features Implementation

### Authentication System

- JWT tokens stored in HTTP-only cookies
- Password validation with strength requirements
- Email verification with 5-digit OTP (15-minute expiry)
- Password reset with crypto-generated tokens
- Rate limiting (max 5 registration attempts per hour)

### Fine Calculation

- Automatic calculation based on overdue hours
- Rate: $0.10 per hour
- Applied when book is returned after due date

### Notification System

- Cron job runs every minute
- Sends email 24 hours after due date
- One-time notification flag to prevent duplicates
- Tracks notification status in database

### File Upload

- Avatar upload to Cloudinary
- Automatic image optimization
- Secure URL generation

## Security Features

- Password hashing with bcrypt
- JWT authentication with HTTP-only cookies
- CORS configuration for frontend origin
- Input validation and sanitization
- Role-based access control
- Protected routes with middleware
- Token expiration handling

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a pull request

## License

This project is licensed under the ISC License.

## Author

Created as a full-stack development project demonstrating modern web application architecture and best practices.
