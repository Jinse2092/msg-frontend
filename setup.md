Build a full-stack real-time chat application with the following requirements:

TECH STACK:

* Frontend: React
* Backend: Node.js with Express
* Real-time: Socket.IO
* Database: MongoDB (Mongoose)
* Image storage: Cloudinary

---

USER FLOW:

* When user opens the site:

  1. Show a form asking:

     * Name (required)
     * Age (required, number)
  2. On submit:

     * Save name, age, and generated userId in localStorage
     * Proceed to chat screen

* If name and age already exist in localStorage:

  * Skip form and go directly to chat

---

USER CHAT UI:

* Show heading: "You are talking to Alen"

* Chat interface with:

  * Message list
  * Input box
  * Send button
  * Image upload button (file + camera)

* Allow sending:

  1. Text messages
  2. Images

* When sending message:

  * Emit via Socket.IO with:
    {
    userId,
    name,
    age,
    type: "text" or "image",
    text OR image URL
    }

---

ADMIN SIDE:

* Route: /login
* Login with username and password (stored in backend via environment variables)
* After login → redirect to /admin

ADMIN DASHBOARD:

* List all users with:

  * name
  * age
  * last message preview
* Click a user → open chat
* Show full chat history (text + images)
* Reply in real-time

---

BACKEND:

* Use Express + Socket.IO
* Maintain userId → socketId mapping

SOCKET EVENTS:

* registerUser (userId, name, age)
* userMessage (text/image)
* adminReply

---

DATABASE (MongoDB):

Users collection:

* userId
* name
* age
* createdAt

Messages collection:

* userId
* sender ("user" or "admin")
* type ("text" or "image")
* text (optional)
* url (optional)
* timestamp

---

API ROUTES:

* POST /login (admin auth)
* GET /messages/:userId (chat history)
* POST /upload (image upload via Cloudinary)

---

CLOUDINARY:

* Upload images from backend
* Return secure_url
* Store only URL in MongoDB

---

SECURITY:

* Use JWT for admin authentication
* Protect /admin route
* Protect admin socket access

---

UI DETAILS:

* Clean chat layout
* User messages on right, admin on left
* Scrollable chat window
* Show image previews

---

OUTPUT:

* Provide full working code:

  * React components (form + chat + admin panel)
  * Node.js backend
  * MongoDB models
  * Cloudinary integration
  * Socket.IO logic

Keep code modular and production-ready.
