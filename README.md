# Local Passport Authentication Service

A Node.js authentication API using Passport.js local strategy with MongoDB.

## What's Inside
- User registration and login using Passport.js
- Password hashing with bcrypt
- Session-based authentication
- Protected API routes
- MongoDB integration

## Setup
1. Install packages: `npm install`
2. Make sure MongoDB is running on port 27017
3. Start server: `node app.js`
4. Server runs on: http://localhost:3000

## API Endpoints

### Register User
```
POST /auth/register
Content-Type: application/json

{
  "username": "yourname",
  "password": "yourpassword"
}
```

### Login
```
POST /auth/login
Content-Type: application/json

{
  "username": "yourname",
  "password": "yourpassword"
}
```

### View Profile (Protected)
```
GET /auth/profile
```
*Note: Must be logged in first*

### Logout
```
GET /auth/logout
```

## How It Works
1. **Register** creates user with hashed password
2. **Login** uses Passport.js local strategy to authenticate
3. **Session** is created and managed by Passport
4. **Profile** checks authentication status
5. **Logout** destroys the session

## Key Features
- **Passport.js Local Strategy** for username/password auth
- **Automatic password hashing** before saving to database
- **Session serialization/deserialization** for user persistence
- **Protected routes** using `req.isAuthenticated()`

## Database
- Database: `passport_local_demo`
- Collection: `users`

## Testing with Postman
1. Register a new user
2. Login with same credentials  
3. Access profile (session automatically maintained)
4. Logout to end session

## Dependencies
- **passport**: Authentication middleware
- **passport-local**: Username/password strategy
- **bcryptjs**: Password hashing
- **express-session**: Session management