# Quick Setup Guide

## Step-by-Step Setup

### 1. Install Dependencies

#### Backend
```bash
cd backend
npm install
```

#### Frontend
```bash
cd frontend
npm install
```

### 2. Configure Environment Variables

Create a `.env` file in the `backend` directory:

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/book-recommendation
JWT_SECRET=your-secret-key-change-in-production-make-it-long-and-random
```

**For MongoDB Atlas (Cloud):**
```env
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/book-recommendation
```

### 3. Start MongoDB

**Local MongoDB:**
- Windows: `net start MongoDB` (run as Administrator)
- Linux/Mac: `sudo systemctl start mongod` or `mongod`

**MongoDB Atlas:**
- No local setup needed, just use the connection string in `.env`

### 4. Run the Application

**Terminal 1 - Backend:**
```bash
cd backend
npm run dev
```

**Terminal 2 - Frontend:**
```bash
cd frontend
npm run dev
```

### 5. Access the Application

- Frontend: http://localhost:3000
- Backend API: http://localhost:5000

## Google Form Setup (Optional but Recommended)

To enable Google Form submission:

1. Open the Google Form: https://forms.gle/qsgEDSgXbgN4tDNm6
2. Right-click on the first field (Book Name) → Inspect
3. Find the `name` attribute (e.g., `name="entry.123456789"`)
4. Repeat for Author Name and Review fields
5. Edit `backend/routes/books.js` and replace:
   - `entry.XXXXXXX` with the Book Name entry ID
   - `entry.YYYYYYY` with the Author Name entry ID
   - `entry.ZZZZZZZ` with the Review entry ID

## Troubleshooting

### "Cannot find module" errors
- Make sure you ran `npm install` in both backend and frontend directories

### MongoDB connection errors
- Verify MongoDB is running
- Check the MONGODB_URI in `.env`
- For Atlas, ensure your IP is whitelisted

### Port already in use
- Change PORT in backend `.env` file
- Or change port in `frontend/vite.config.js`

### CORS errors
- Ensure backend is running on port 5000
- Check that CORS is enabled in `backend/server.js` (it is by default)

## Default Test Account

After starting the app, you can:
1. Register a new account at http://localhost:3000/register
2. Or use any email/password to create an account

## Next Steps

1. Register/Login
2. View default recommended books
3. Submit a new book recommendation
4. Try the search feature

Enjoy your Book Recommendation App! 📚






