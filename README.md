# Backend MERN - Calendary

Project build with nodejs and mongodb

## Installation & Setup Instructions

- **Clone the repository** and navigate to the project directory
- **Install dependencies** by running `npm install` or `yarn install`
- **Configure environment variables** by creating a `.env` file with:
  - `MONGODB_URI` - MongoDB database connection string
  - `JWT_SECRET` - Secret key for JWT token generation
  - `PORT` - Server port (default: 3000)
  - `NODE_ENV` - Development or production environment
- **Start the development server** with `npm run dev` (requires nodemon)
- **Test the API** using Postman, Insomnia, or similar tools

## API Endpoints

- **Authentication Routes** (`/api/auth`)
  - Register new users
  - User login
  - Token refresh
- **Events Routes** (`/api/events`)
  - Create, read, update, delete calendar events
  - Retrieve user events
- **Protected Routes** - Use JWT bearer token in Authorization header

## Project Structure

- `controllers/` - Business logic for auth and events
- `models/` - Mongoose schemas (Usuario, Evento)
- `routes/` - API route handlers
- `middlewares/` - Authentication and validation middleware
- `helpers/` - Utility functions (JWT, date validation)
- `database/` - Database configuration

## Technologies Used

- **Express.js** - Web framework
- **MongoDB/Mongoose** - Database and ODM
- **JWT** - Authentication tokens
- **bcryptjs** - Password encryption
- **express-validator** - Input validation
- **CORS** - Cross-origin resource sharing

## Development Guidelines

- Use `nodemon` for auto-reload during development
- Validate all incoming requests before processing
- Protect sensitive routes with JWT middleware
- Handle errors gracefully with appropriate status codes
- Test endpoints thoroughly before deploying
