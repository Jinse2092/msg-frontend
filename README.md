# Real-time Chat Application (Msger)

A production-ready full-stack chat application with real-time messaging, image sharing, and admin dashboard.

## 📁 Project Structure

```
msger/
├── frontend/                 # React application
│   ├── src/
│   │   ├── components/      # React components
│   │   ├── context/         # Socket.IO context
│   │   ├── pages/           # Page components
│   │   ├── styles/          # CSS files
│   │   ├── App.js
│   │   └── index.js
│   ├── public/
│   │   └── index.html
│   └── package.json
│
└── backend/                  # Node.js Express server
    ├── models/              # MongoDB schemas
    ├── routes/              # API routes
    ├── controllers/         # Route handlers
    ├── middleware/          # Auth middleware
    ├── socketHandler.js     # Socket.IO logic
    ├── server.js            # Main server file
    ├── package.json
    └── .env.example         # Environment variables template
```

## 🚀 Quick Start

### Prerequisites
- Node.js (v14+)
- MongoDB (local or Atlas)
- Cloudinary account

### Backend Setup

1. **Navigate to backend folder:**
   ```bash
   cd backend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Create `.env` file from template:**
   ```bash
   cp .env.example .env
   ```

4. **Configure `.env` with your values:**
   ```
   MONGODB_URI=mongodb://localhost:27017/msger
   JWT_SECRET=your_secret_key
   ADMIN_USERNAME=admin
   ADMIN_PASSWORD=password
   CLOUDINARY_CLOUD_NAME=your_cloud_name
   CLOUDINARY_API_KEY=your_api_key
   CLOUDINARY_API_SECRET=your_api_secret
   PORT=5000
   CLIENT_URL=http://localhost:3000
   ```

5. **Start the backend:**
   ```bash
   npm start
   # or for development with auto-reload:
   npm run dev
   ```

### Frontend Setup

1. **Navigate to frontend folder:**
   ```bash
   cd frontend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the frontend:**
   ```bash
   npm start
   ```

The application will open at `http://localhost:3000`

## 🎯 Features

### User Side
- ✅ Enter name & age on first visit
- ✅ Auto-save to localStorage
- ✅ Real-time text messaging
- ✅ Image upload & preview
- ✅ Message history
- ✅ Auto-connection status

### Admin Side
- ✅ Secure login (username/password)
- ✅ JWT authentication
- ✅ View all users with last message preview
- ✅ Click user to view full chat history
- ✅ Send real-time replies
- ✅ Upload images in replies

### Backend
- ✅ Express.js REST API
- ✅ Socket.IO real-time messaging
- ✅ MongoDB persistence
- ✅ Cloudinary image uploads
- ✅ JWT authentication
- ✅ User-socketId mapping

## 📡 API Routes

### Authentication
- `POST /api/auth/login` - Admin login

### Messages
- `GET /api/messages/:userId` - Get chat history
- `POST /api/messages/upload` - Upload image to Cloudinary

## 🔌 Socket Events

### Client → Server
- `registerUser` - Register user on connection
- `userMessage` - Send text/image message
- `adminReply` - Admin sends reply (admin only)

### Server → Client
- `userRegistered` - User registered successfully
- `newUserMessage` - New user message (to admin)
- `adminMessage` - Message from admin
- `messageSent` - Message sent confirmation
- `adminReplySent` - Admin reply confirmation

## 💾 Database Models

### Users Collection
```javascript
{
  userId: String,           // Unique identifier
  name: String,             // User name
  age: Number,              // User age
  createdAt: Date,          // Account creation
  lastMessageAt: Date,      // Last message time
  lastMessagePreview: String // Preview of last message
}
```

### Messages Collection
```javascript
{
  userId: String,           // User identifier
  sender: "user" | "admin", // Message source
  type: "text" | "image",   // Message type
  text: String,             // Text content (if type=text)
  url: String,              // Image URL (if type=image)
  timestamp: Date           // Message time
}
```

## 🔐 Security Features

- ✅ JWT tokens for admin authentication
- ✅ Environment variable storage for credentials
- ✅ Protected admin routes
- ✅ Socket.IO event validation
- ✅ CORS configured
- ✅ File upload validation

## 🎨 UI/UX

- Modern gradient design
- Responsive layout
- Smooth animations
- User messages on right, admin on left
- Auto-scrolling chat window
- Image previews
- Connection status indicator

## 🛠️ Tech Stack

**Frontend:**
- React 18
- Socket.IO Client
- Axios
- React Router
- CSS3

**Backend:**
- Node.js
- Express.js
- Socket.IO
- MongoDB & Mongoose
- JWT
- Cloudinary SDK

## 📝 Environment Variables

Copy `.env.example` to `.env` and fill in your values:

```bash
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
ADMIN_USERNAME=admin
ADMIN_PASSWORD=your_password
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
PORT=5000
CLIENT_URL=http://localhost:3000
```

## 🚨 Important Notes

1. **MongoDB Setup:**
   - Local: Ensure MongoDB is running on localhost:27017
   - Atlas: Use connection string in MONGODB_URI

2. **Cloudinary Setup:**
   - Sign up at cloudinary.com
   - Get your cloud name, API key, and API secret
   - Add them to .env

3. **Admin Login:**
   - Default credentials are set via environment variables
   - Change them in production!

4. **Ports:**
   - Frontend: 3000
   - Backend: 5000
   - Ensure both ports are available

## 📦 Production Deployment

For production, you'll need to:
1. Build frontend: `npm run build`
2. Set production environment variables
3. Use a process manager (PM2) for Node.js
4. Set up SSL/TLS certificates
5. Configure proper CORS origin
6. Use a reverse proxy (Nginx)

## 🐛 Troubleshooting

**Connection refused errors:**
- Check MongoDB is running
- Verify connection string in .env

**Image upload fails:**
- Verify Cloudinary credentials
- Check file size limits
- Ensure proper CORS headers

**Socket.IO connection issues:**
- Check backend is running on port 5000
- Verify CLIENT_URL in .env
- Check browser console for errors

## 📄 License

MIT

## 👤 Author

Your name here

---

**Happy Coding! 🚀**
"# msger" 
