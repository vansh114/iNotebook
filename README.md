# iNotebook - Your Notes Secured in the Cloud

A full-stack note-taking application built with the MERN stack (MongoDB, Express.js, React.js, Node.js) that allows users to securely create, read, update, and delete their personal notes in the cloud.

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [API Endpoints](#api-endpoints)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

- **User Authentication**: Secure user registration and login with JWT tokens
- **CRUD Operations**: Create, read, update, and delete notes
- **User-specific Notes**: Each user can only access their own notes
- **Responsive Design**: Mobile-friendly interface using Bootstrap
- **Real-time Alerts**: Success and error notifications
- **Secure Storage**: Password hashing with bcrypt
- **Cloud-based**: Notes are stored securely in MongoDB
- **Tag Support**: Organize notes with custom tags

## 🛠 Tech Stack

### Backend

- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB object modeling
- **JWT** - JSON Web Tokens for authentication
- **bcryptjs** - Password hashing
- **express-validator** - Input validation
- **cors** - Cross-Origin Resource Sharing
- **dotenv** - Environment variable management

### Frontend

- **React.js** - Frontend library
- **React Router** - Client-side routing
- **Context API** - State management
- **Bootstrap 5** - CSS framework
- **Font Awesome** - Icons

## 📁 Project Structure

```
iNotebook/
├── backend/                  # Backend Node.js application
│   ├── middleware/           # Express middleware
│   │   └── fetchuser.js      # Authentication middleware
│   ├── models/               # Mongoose data models
│   │   ├── Note.js           # Note schema definition
│   │   └── User.js           # User schema definition
│   ├── routes/               # API routes
│   │   ├── auth.js           # Authentication routes
│   │   └── notes.js          # Notes CRUD routes
│   ├── db.js                 # Database connection
│   └── index.js              # Express server setup
├── public/                   # Static files
├── src/                      # Frontend React application
│   ├── components/           # React components
│   │   ├── AddNote.js        # Form to add new notes
│   │   ├── Alert.js          # Notification component
│   │   ├── Login.js          # Login form
│   │   ├── Navbar.js         # Navigation bar
│   │   ├── Noteitem.js       # Individual note component
│   │   ├── Notes.js          # Notes container
│   │   └── Signup.js         # Registration form
│   ├── context/              # React context
│   │   └── notes/            # Notes state management
│   ├── App.js                # Main React component
│   └── index.js              # React entry point
```

## 🚀 Installation

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- MongoDB (local installation or MongoDB Atlas)

### Backend Setup

#### 1. Clone the repository

```bash
git clone https://github.com/yourusername/inotebook.git
cd inotebook
```

#### 2. Install backend dependencies

```bash
cd backend
npm install
```

#### 3. Create a .env file in the backend directory with the following variables:

```
PORT=5000
MONGO_URI=mongodb://localhost:27017/inotebook
JWT_SECRET=your_jwt_secret_here
```

#### 4. Start the backend server

```bash
nodemon index.js
```

Server will run on http://localhost:5000

### Frontend Setup

#### 1. Open a new terminal and navigate to the project root

```bash
cd inotebook
```

#### 2. Install frontend dependencies

```bash
npm install
```

#### 3. Create a .env file in the root directory with:

```
REACT_APP_API_URL=http://localhost:5000
```

#### 4. Start the React development server

```bash
npm start
```

Application will run on http://localhost:3000

### Run Both Concurrently

```bash
npm run both
```

## 🔌 API Endpoints

### Authentication Routes (/api/auth)

- **POST** `/api/auth/createuser` - Register a new user
- **POST** `/api/auth/login` - Login a user
- **POST** `/api/auth/getuser` - Get logged-in user details (requires auth token)

### Notes Routes (/api/notes)

- **GET** `/api/notes/fetchallnotes` - Get all notes for logged-in user
- **POST** `/api/notes/addnote` - Create a new note
- **PUT** `/api/notes/updatenote/:id` - Update an existing note
- **DELETE** `/api/notes/deletenote/:id` - Delete a note

## 💻 Usage

1. Register a new account or login with existing credentials
2. Create notes with title, description, and optional tags
3. View all your notes on the home page
4. Edit or delete notes using the provided buttons
5. Use the tag feature to organize your notes
6. Logout when finished to secure your account

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the ISC License - see the backend/package.json file for details.

## 🔮 Future Enhancements

- Rich text editor for notes
- Note sharing functionality
- Collaborative editing
- Note categories and better organization
- Mobile application
- Dark/Light theme toggle
- Export notes to PDF/Word
- Search functionality
- Reminders and notifications
