# Tollywood Movie Finder - Backend API

Complete backend API for the Tollywood Movie Finder Quiz Game built with **Node.js, Express, and MongoDB**.

## 🎯 Features

- ✅ User Authentication (Register/Login with JWT)
- ✅ Movie Management System
- ✅ Quiz Questions with Multiple Choice
- ✅ Game Score Tracking
- ✅ Leaderboard System
- ✅ User Statistics
- ✅ CORS Enabled
- ✅ Error Handling Middleware

## 📁 Project Structure

```
backend/
├── config/
│   └── database.js          # MongoDB connection
├── middleware/
│   ├── auth.js              # JWT authentication
│   └── errorHandler.js      # Error handling
├── models/
│   ├── User.js              # User schema
│   ├── Movie.js             # Movie schema
│   ├── Question.js          # Question schema
│   └── GameScore.js         # Score tracking schema
├── routes/
│   ├── auth.js              # Authentication endpoints
│   ├── movies.js            # Movie endpoints
│   ├── questions.js         # Question endpoints
│   └── scores.js            # Leaderboard & scores
├── server.js                # Main server file
├── package.json             # Dependencies
├── .env.example             # Environment variables template
└── README.md                # This file
```

## 🚀 Installation & Setup

### 1. Install Dependencies
```bash
cd backend
npm install
```

### 2. Configure Environment Variables
```bash
cp .env.example .env
```

Edit `.env` and update:
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/tollywood-movie-finder
JWT_SECRET=your_secret_key_here
NODE_ENV=development
```

### 3. Start MongoDB
Make sure MongoDB is running on your system:
```bash
# macOS with Homebrew
brew services start mongodb-community

# Windows
# Start MongoDB from Services or use mongod command

# Linux
sudo systemctl start mongod
```

### 4. Run the Server
```bash
# Development mode (with auto-reload)
npm run dev

# Production mode
npm start
```

Server will run on: `http://localhost:5000`

## 🔌 API Endpoints

### Authentication Routes (`/api/auth`)

#### Register
```
POST /api/auth/register
Content-Type: application/json

{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "password123"
}

Response:
{
  "message": "User registered successfully",
  "token": "jwt_token_here",
  "user": {
    "id": "user_id",
    "username": "john_doe",
    "email": "john@example.com"
  }
}
```

#### Login
```
POST /api/auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "password123"
}

Response:
{
  "message": "Login successful",
  "token": "jwt_token_here",
  "user": {
    "id": "user_id",
    "username": "john_doe",
    "email": "john@example.com"
  }
}
```

### Movies Routes (`/api/movies`)

#### Get All Movies
```
GET /api/movies?category=Recent&limit=10&skip=0

Response:
{
  "total": 50,
  "movies": [...]
}
```

#### Get Single Movie
```
GET /api/movies/:id

Response: { movie object }
```

#### Create Movie (Admin)
```
POST /api/movies
Content-Type: application/json

{
  "title": "Chandramukhi",
  "releaseYear": 2005,
  "director": "P. Vasu",
  "actor": "Rajinikanth",
  "actress": "Jyothika",
  "poster": "url_to_poster",
  "category": "Classic"
}
```

### Questions Routes (`/api/questions`)

#### Get Quiz Questions
```
GET /api/questions/quiz?difficulty=Medium&limit=10
Authorization: Bearer <token>

Response: [array of questions with shuffled options]
```

#### Get Questions by Movie
```
GET /api/questions/movie/:movieId

Response: [array of questions for that movie]
```

#### Create Question (Admin)
```
POST /api/questions
Content-Type: application/json

{
  "movieId": "movie_id",
  "questionText": "Who is the hero in this movie?",
  "questionType": "actor",
  "options": [
    { "text": "Option 1", "isCorrect": true },
    { "text": "Option 2", "isCorrect": false }
  ],
  "difficulty": "Easy",
  "points": 10
}
```

### Scores Routes (`/api/scores`)

#### Submit Game Score
```
POST /api/scores/submit
Authorization: Bearer <token>
Content-Type: application/json

{
  "score": 85,
  "correctAnswers": 8,
  "totalQuestions": 10,
  "difficulty": "Medium",
  "timeTaken": 120,
  "answers": [...]
}

Response:
{
  "message": "Score submitted successfully",
  "gameScore": { score object }
}
```

#### Get User Scores
```
GET /api/scores/user
Authorization: Bearer <token>

Response: [array of user's game scores]
```

#### Get Leaderboard
```
GET /api/scores/leaderboard?limit=10

Response: [array of top users with highest scores]
```

## 🔐 Authentication

All protected routes require a JWT token in the Authorization header:

```
Authorization: Bearer <your_jwt_token>
```

## 📊 Database Schemas

### User Schema
- username (String, unique)
- email (String, unique)
- password (String, hashed)
- totalGames (Number)
- highestScore (Number)
- averageScore (Number)
- timestamps

### Movie Schema
- title (String)
- releaseYear (Number)
- director (String)
- actor (String)
- actress (String)
- poster (String, URL)
- category (String)
- imdbRating (Number)
- plot (String)

### Question Schema
- movieId (ObjectId, ref to Movie)
- questionText (String)
- questionType (String)
- options (Array of {text, isCorrect})
- difficulty (String)
- points (Number)

### GameScore Schema
- userId (ObjectId, ref to User)
- score (Number)
- correctAnswers (Number)
- totalQuestions (Number)
- difficulty (String)
- timeTaken (Number)
- answers (Array)
- timestamps

## 🛠️ Technologies Used

- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM for MongoDB
- **JWT** - Authentication
- **bcryptjs** - Password hashing
- **CORS** - Cross-origin resource sharing

## 📝 Future Enhancements

- Add admin dashboard
- Implement role-based access control
- Add real-time notifications
- Implement payment gateway (optional)
- Add social features (sharing scores)
- Implement caching with Redis

## 📄 License

MIT License

## 👨‍💻 Contributing

Feel free to submit issues and enhancement requests!

---

**Happy Coding! 🎉**
