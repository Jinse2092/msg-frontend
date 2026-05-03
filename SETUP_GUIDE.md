# Build Instructions for Msger Chat Application

## Quick Start Guide

Follow these steps to get the application running:

### Step 1: Backend Setup

```bash
# Navigate to backend directory
cd backend

# Install dependencies
npm install

# Create environment file
cp .env.example .env

# Edit .env with your configuration
# - MongoDB URI
# - Cloudinary credentials
# - Admin username/password
# - JWT secret

# Start the server
npm start
# For development with auto-reload:
npm run dev
```

The backend will run on `http://localhost:5000`

### Step 2: Frontend Setup

```bash
# In a new terminal, navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Start the development server
npm start
```

The frontend will open at `http://localhost:3000`

### Step 3: Configure Services

**MongoDB:**
- Install MongoDB locally, OR
- Use MongoDB Atlas (cloud): https://www.mongodb.com/cloud/atlas
- Add connection string to backend/.env

**Cloudinary:**
- Sign up at https://cloudinary.com
- Get Cloud Name, API Key, API Secret
- Add to backend/.env

**Admin Credentials:**
- Set ADMIN_USERNAME and ADMIN_PASSWORD in backend/.env
- Login at http://localhost:3000/login

## User Flows

### First-Time User:
1. Visit http://localhost:3000
2. Enter name and age
3. Click "Start Chatting"
4. Chat window opens - ready to send messages!

### Returning User:
- Data saved in localStorage
- Automatically proceeds to chat

### Admin:
1. Visit http://localhost:3000/login
2. Enter admin credentials
3. View all users and chat history
4. Reply to user messages in real-time

## Testing Checklist

- [ ] Backend server starts without errors
- [ ] MongoDB connection successful
- [ ] Frontend loads on port 3000
- [ ] User can enter name/age and proceed
- [ ] Chat messages send and display
- [ ] Image upload works
- [ ] Admin login works
- [ ] Admin can see user list
- [ ] Admin can view chat history
- [ ] Admin replies appear for users

## Common Issues & Solutions

**Backend won't start:**
```bash
# Check Node version (need v14+)
node --version

# Check port 5000 is available
# On Windows, check what's using port 5000
netstat -ano | findstr :5000
```

**MongoDB connection error:**
- Verify MongoDB is running: `mongod` command
- Check connection string in .env

**Cloudinary upload fails:**
- Verify API credentials in .env
- Check Cloudinary dashboard for quota

**Socket.IO connection issues:**
- Check frontend console for errors
- Verify CLIENT_URL in backend .env
- Ensure backend is running on port 5000

## File Structure Reminder

```
msger/
├── backend/
│   ├── models/              (User, Message schemas)
│   ├── routes/              (API endpoints)
│   ├── controllers/         (Route logic)
│   ├── middleware/          (Auth)
│   ├── socketHandler.js     (Real-time logic)
│   ├── server.js            (Main app)
│   └── .env                 (Your config)
│
└── frontend/
    ├── src/
    │   ├── components/      (UserForm, ChatPage, AdminDashboard, AdminLogin)
    │   ├── context/         (SocketContext for state management)
    │   ├── styles/          (CSS files)
    │   └── App.js           (Main router)
    └── public/
        └── index.html
```

## Next Steps

1. ✅ Get MongoDB working
2. ✅ Get Cloudinary credentials
3. ✅ Install and start backend
4. ✅ Install and start frontend
5. ✅ Test user flow
6. ✅ Test admin flow
7. 🚀 Deploy to production (optional)

---

**Need Help?** Check the error messages and the "Common Issues" section above!
