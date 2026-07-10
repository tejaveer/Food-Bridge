# FoodBridge

FoodBridge is a MERN web application designed to reduce food wastage and improve food security by connecting food donors and receivers in real time.

## Features
- Role-based authentication for Admin, Donor, and Receiver
- JWT authentication with password hashing
- Real-time donation notifications with Socket.IO
- Nearby donation discovery using geolocation queries
- Admin analytics dashboard and user management APIs
- Donor upload workflow and receiver request tracking
- Tailwind CSS-driven modern frontend UI

## Backend Setup
1. Navigate to `backend`
2. Copy `.env.example` to `.env` and fill in MongoDB and JWT secrets
3. Run `npm install`
4. Start server with `npm run dev`

## Frontend Setup
1. Navigate to `frontend`
2. Run `npm install`
3. Start frontend with `npm run dev`
4. Use `VITE_API_URL` to point to your backend API if not running on `http://localhost:5000`

## Project Structure
- `backend/` - Express API, MongoDB models, authentication, donations, requests, notifications, admin analytics
- `frontend/` - React app with pages for landing, login, register, dashboards, donation upload, browsing, and notifications

## Notes
This scaffold implements the core FoodBridge workflow and can be extended with real-time chat, QR code verification, Cloudinary file uploads, and Google Maps integration.
