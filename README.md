# CarBarn

CarBarn is a Node.js and Express-based car service booking web application with user authentication, service listings, accessory shopping, and an admin dashboard for managing services, accessories, and bookings.

## Features

- Public landing page with home, about, and service overview
- User signup / login flow
- Authenticated booking process with booking confirmation and success pages
- Authenticated accessories shop and cart-like browsing experience
- Admin dashboard for service and accessory management
- Booking history and completed booking tracking for admins
- EJS templates with Bootstrap styling
- MongoDB persistence via Mongoose

## Tech Stack

- Node.js
- Express
- EJS
- MongoDB / Mongoose
- Bootstrap
- dotenv
- bcrypt / bcryptjs
- jsonwebtoken

## Project Structure

- `app.js` – main application entrypoint
- `config/db.js` – database connection setup
- `controllers/` – request handlers for pages, admin, accessories, services, and users
- `middleware/` – auth middleware for user and admin routes
- `models/` – Mongoose models for users, bookings, services, accessories, and admin
- `routes/` – route definitions for public pages and admin area
- `views/` – EJS templates for public pages, admin pages, and partials
- `public/` – static assets (CSS, JS, images)

## Installation

1. Clone the repository:

```bash
git clone <repo-url>
cd CarBarn
```

2. Install dependencies:

```bash
npm install
```

3. Create a `.env` file in the project root with the required variables:

```env
PORT=3000
MONGODB_URI=<your-mongodb-connection-string>
JWT_SECRET=<your-jwt-secret>
```

4. Start the application:

```bash
npm start
```

5. Open your browser at `http://localhost:3000`

## Admin Routes

- `GET /admin/login` – admin login page
- `GET /admin/dashboard` – admin dashboard
- `GET /admin/services` – list services
- `GET /admin/accessories` – list accessories
- `GET /admin/bookings` – active bookings
- `GET /admin/bookings/history` – completed bookings

## Notes

- `app.js` loads the environment variables, connects to MongoDB, and starts the Express server.
- Public routes are defined in `routes/pagesRoutes.js`.
- Admin routes are defined in `routes/adminRoutes.js`.
- Authentication middleware controls access to protected pages and admin actions.

## License

This project is released under the ISC License.

