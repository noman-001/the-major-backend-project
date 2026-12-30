# 🎬 VideoTube — Backend API

A RESTful backend API for **VideoTube**, a full-stack video-sharing platform inspired by YouTube. Built with **Node.js**, **Express**, and **MongoDB**, with media uploads handled via **Multer** and **Cloudinary**.

### 🔗 Quick Links

* **Live Frontend:** <https://videotube-frontend-self.vercel.app>
* **Frontend Repository:** [videotube-frontend](https://github.com/noman-001/videotube-frontend)
* **Backend Deployment:** Render (`https://videotube-backend-uww3.onrender.com`)

## ✨ Features

* **Authentication & Authorization:** Secure JWT-based authentication (access & refresh tokens via HTTP-only cookies) with password hashing.
* **Media Uploads:** Avatar, cover image, video, and thumbnail uploads powered by Multer and Cloudinary.
* **Video Management:** Upload, fetch, update, delete, and stream videos.
* **Social Interactions:** Likes, comments, and channel subscriptions.
* **User Channels & Profiles:** Channel stats, subscriber counts, and watch history.
* **CORS Configured:** Properly linked to the deployed Vercel frontend domain.

## 🛠️ Tech Stack

* **Runtime & Framework:** Node.js, Express.js
* **Database:** MongoDB (with Mongoose)
* **Authentication:** JSON Web Tokens (JWT), bcrypt
* **File Handling & Storage:** Multer, Cloudinary
* **Deployment:** Render

## 🚀 Local Setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/noman-001/videotube-backend.git
   cd videotube-backend
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Configure environment variables**
   Create a `.env` file in the root directory and add the following variables:

   ```env
   PORT=8000
   MONGODB_URI=your_mongodb_connection_string
   CORS_ORIGIN=http://localhost:5173
   ACCESS_TOKEN_SECRET=your_access_token_secret
   ACCESS_TOKEN_EXPIRY=1d
   REFRESH_TOKEN_SECRET=your_refresh_token_secret
   REFRESH_TOKEN_EXPIRY=10d
   CLOUDINARY_CLOUD_NAME=your_cloud_name
   CLOUDINARY_API_KEY=your_api_key
   CLOUDINARY_API_SECRET=your_api_secret
   ```

   *(For production on Render, set `CORS_ORIGIN` to `https://videotube-frontend-self.vercel.app` with no trailing slash.)*

4. **Start the server**

   ```bash
   npm run dev
   ```

   *(or `npm start` for production)*

## 📡 Key API Routes

Base URL: `/api/v1`

* **Users & Auth:** `/users/register`, `/users/login`, `/users/logout`, `/users/refresh-token`, `/users/current-user`
* **Videos:** `/videos` (fetch, upload, update, delete)
* **Likes:** `/likes`
* **Comments:** `/comments`
* **Subscriptions:** `/subscriptions`

## 📌 Note on Cold Starts

Because this API is hosted on Render's free tier, the server may spin down after periods of inactivity. The first request after a break can take ~30–50 seconds to wake up.

## 👤 Author

* **Mohd Noman** — [@noman-001](https://github.com/noman-001)

## Project Structure

```text
src/
├── controllers/      # Route handlers and business logic
├── db/               # MongoDB connection setup
├── middlewares/      # JWT verification & Multer upload configs
├── models/           # Mongoose schemas (User, Video, Subscription, Playlist, Comment, Like, Tweet)
├── routes/           # Modular Express routers
├── utils/            # ApiError, ApiResponse, asyncHandler, Cloudinary uploader
├── app.js            # Express app configuration & route mounting
├── constants.js      # Database name and app constants
└── index.js          # Server entry point
