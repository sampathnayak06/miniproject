# Book Recommendation for Beginners Engineering Students

A full-stack MERN application that allows users to recommend books for engineering students. Users can register, login, submit book recommendations, and search through saved books.

## Features

- 🔐 **JWT Authentication** - Secure login and registration with JWT tokens
- 📚 **Book Recommendations** - Submit and view book recommendations
- 🔍 **Live Search** - Real-time search with 300ms debounce
- 📝 **Google Form Integration** - Automatically submits to Google Form
- 🎨 **Modern UI** - Built with React and TailwindCSS
- 📱 **Responsive Design** - Works on all devices

## Tech Stack

### Frontend
- React 18
- React Router DOM
- TailwindCSS
- Axios
- Vite

### Backend
- Node.js
- Express.js
- MongoDB with Mongoose
- JWT (jsonwebtoken)
- bcryptjs
- CORS

## Project Structure

```
miniproject/
├── backend/
│   ├── models/
│   │   ├── User.js          # User schema with password hashing
│   │   └── Book.js           # Book schema
│   ├── routes/
│   │   ├── auth.js           # Register & Login routes
│   │   └── books.js          # Book CRUD routes
│   ├── middleware/
│   │   └── auth.js           # JWT authentication middleware
│   ├── server.js             # Express server setup
│   ├── package.json
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Register.jsx
│   │   │   ├── Login.jsx
│   │   │   ├── BookSubmit.jsx
│   │   │   └── RecommendedBooks.jsx
│   │   ├── components/
│   │   │   ├── Navbar.jsx
│   │   │   └── SearchBar.jsx
│   │   ├── utils/
│   │   │   └── api.js        # Axios API calls
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   └── postcss.config.js
└── README.md
```

## Prerequisites

- Node.js (v18 or higher recommended)
- MongoDB (local installation or MongoDB Atlas)
- npm or yarn

## Setup Instructions

### 1. Clone or Navigate to Project Directory

```bash
cd miniproject
```

### 2. Backend Setup

```bash
# Navigate to backend directory
cd backend

# Install dependencies
npm install

# Create .env file (copy from .env.example)
# On Windows (PowerShell):
Copy-Item .env.example .env

# On Linux/Mac:
cp .env.example .env

# Edit .env file and set your MongoDB URI and JWT secret
# MONGODB_URI=mongodb://localhost:27017/book-recommendation
# JWT_SECRET=your-secret-key-change-in-production
# PORT=5000
```

### 3. Frontend Setup

```bash
# Navigate to frontend directory (from project root)
cd frontend

# Install dependencies
npm install
```

### 4. Start MongoDB

Make sure MongoDB is running on your system:

```bash
# If MongoDB is installed locally, start the service
# On Windows (as Administrator):
net start MongoDB

# On Linux/Mac:
sudo systemctl start mongod
# or
mongod
```

Or use MongoDB Atlas (cloud) and update the `MONGODB_URI` in `.env`.

### 5. Run the Application

#### Terminal 1 - Backend Server

```bash
cd backend
npm run dev
# or
npm start
```

The backend server will run on `http://localhost:5000`

#### Terminal 2 - Frontend Server

```bash
cd frontend
npm run dev
```

The frontend will run on `http://localhost:3000`

## API Endpoints

### Authentication

- `POST /api/auth/register` - Register a new user
  ```json
  {
    "username": "john_doe",
    "email": "john@example.com",
    "password": "password123"
  }
  ```

- `POST /api/auth/login` - Login user
  ```json
  {
    "email": "john@example.com",
    "password": "password123"
  }
  ```

### Books

- `POST /api/books/add` - Add a new book (requires authentication)
  ```json
  {
    "bookName": "Introduction to Algorithms",
    "authorName": "CLRS",
    "review": "Great book for beginners"
  }
  ```

- `GET /api/books/list?search=query` - Get all books with optional search (requires authentication)

- `GET /api/books/search?q=query` - Search books (requires authentication)

## Default Recommended Books

The app includes 5 default recommended books:

1. Introduction to Algorithms — CLRS
2. Computer Networking — Kurose & Ross
3. Digital Logic & Computer Design — M. Morris Mano
4. The C Programming Language — Kernighan & Ritchie
5. Engineering Mathematics — B.S. Grewal

## Google Form Integration

The app automatically submits book data to the Google Form: `https://forms.gle/qsgEDSgXbgN4tDNm6`

**Important Note:** To make the Google Form submission work properly, you need to:

1. Open the Google Form in a browser
2. Right-click on each form field and select "Inspect"
3. Find the `name` attribute (e.g., `entry.123456789`)
4. Replace the placeholder entry IDs in `backend/routes/books.js` with the actual entry IDs

The current implementation uses placeholder IDs (`entry.XXXXXXX`, etc.) which need to be replaced.

## Features Explained

### Authentication
- Passwords are hashed using bcrypt before storing
- JWT tokens are used for session management
- Tokens expire after 7 days

### Search Feature
- Real-time search with 300ms debounce
- Searches both book name and author name
- Case-insensitive search
- Updates results as you type

### Book Submission
- Validates all fields
- Saves to MongoDB
- Attempts to submit to Google Form
- Shows success/error messages

## Troubleshooting

### MongoDB Connection Error
- Ensure MongoDB is running
- Check the `MONGODB_URI` in `.env`
- For MongoDB Atlas, ensure your IP is whitelisted

### Port Already in Use
- Change the port in `backend/.env` or `frontend/vite.config.js`
- Or stop the process using the port

### CORS Errors
- Ensure backend CORS is configured (already done in `server.js`)
- Check that backend is running on port 5000

### Google Form Not Submitting
- Check browser console for errors
- Verify entry IDs are correct
- Google Forms may have CORS restrictions

## Development

### Backend Development
```bash
cd backend
npm run dev  # Uses nodemon for auto-restart
```

### Frontend Development
```bash
cd frontend
npm run dev  # Vite dev server with hot reload
```

### Build for Production

#### Frontend
```bash
cd frontend
npm run build
npm run preview
```

#### Backend
```bash
cd backend
npm start
```

## Environment Variables

### Backend (.env)
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/book-recommendation
JWT_SECRET=your-secret-key-change-in-production
```

## License

This project is open source and available for educational purposes.

## Author

Built as a mini project for engineering students.






