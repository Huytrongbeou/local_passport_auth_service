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
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/360052d0-ed5c-4738-bdd1-4e2cd6ade72a" />
### Check user in database after register
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/7830c432-a4ca-47f7-9251-8fa57414cae0" />

### Login
```
POST /auth/login
Content-Type: application/json

{
  "username": "yourname",
  "password": "yourpassword"
}
```
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/06e33a52-d531-4321-9ffc-c922da1f3552" />
### Check cookie after login
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/50f0fa54-8839-4c07-a166-0df9c5de7f2d" />

### View Profile (Protected)
```
GET /auth/profile
```
*Note: Must be logged in first*
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/26ed170a-1af8-4c8d-b10b-fabba6367fda" />

### Logout
```
GET /auth/logout
```
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5a3fdc05-6c72-4c61-90bd-c87a50a132a6" />
##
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
