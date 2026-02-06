# Google Drive Clone - Cloud Storage Application

A full-stack Google Drive clone that allows users to upload, download, organize, and manage files in the cloud using AWS S3 for storage.

## Tech Stack

**Frontend:** React 18, Tailwind CSS, Radix UI, Framer Motion, React Router v6, Axios

**Backend:** Node.js, Express.js, MongoDB (Mongoose), AWS S3, JWT Authentication

**Services:** AWS S3 (file storage), Brevo (transactional emails), Google OAuth 2.0

## Features

- User registration with email activation
- Login with email/password or Google OAuth
- Forgot/reset password flow via email
- File upload with drag-and-drop (react-dropzone)
- File download via S3 presigned URLs
- Folder creation and navigation with breadcrumbs
- File search
- Grid and list view for files
- Rate limiting and security headers (Helmet)
- Responsive UI

## Project Structure

```
googledrive-cloud-storage/
├── googledrive-backend/       # Express.js REST API
│   ├── config/                # DB, AWS, email config
│   ├── middleware/             # Auth & error handling
│   ├── models/                # Mongoose models (User, File)
│   ├── routes/                # Auth & file routes
│   └── server.js              # Entry point
├── googledrive-frontend/      # React SPA
│   ├── src/
│   │   ├── components/
│   │   │   ├── auth/          # Login, Register, Reset, Activate
│   │   │   ├── dashboard/     # Dashboard, FileGrid, Sidebar, Navbar
│   │   │   └── ui/            # Reusable UI components (Radix-based)
│   │   ├── contexts/          # AuthContext
│   │   └── App.js             # Routes & app shell
│   └── public/
└── README.md
```

## Getting Started

### Prerequisites

- Node.js (v16+)
- MongoDB (Atlas or local)
- AWS account with S3 bucket
- Google OAuth Client ID

### Backend Setup

```bash
cd googledrive-backend
npm install
cp .env.example .env
# Fill in your environment variables in .env
npm run dev
```

The backend runs on `http://localhost:5000`.

### Frontend Setup

```bash
cd googledrive-frontend
npm install
cp .env.example .env
# Fill in your environment variables in .env
npm start
```

The frontend runs on `http://localhost:3000`.

### Environment Variables

**Backend (.env)**

| Variable | Description |
|---|---|
| `PORT` | Server port (default: 5000) |
| `NODE_ENV` | development / production |
| `MONGODB_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret key for JWT tokens |
| `JWT_EXPIRE` | Token expiry (e.g., 7d) |
| `AWS_ACCESS_KEY_ID` | AWS access key |
| `AWS_SECRET_ACCESS_KEY` | AWS secret key |
| `AWS_REGION` | AWS region |
| `AWS_S3_BUCKET` | S3 bucket name |
| `GOOGLE_CLIENT_ID` | Google OAuth client ID |
| `BREVO_API_KEY` | Brevo API key for emails |
| `FRONTEND_URL` | Frontend URL for email links |

**Frontend (.env)**

| Variable | Description |
|---|---|
| `REACT_APP_API_URL` | Backend API URL |
| `REACT_APP_GOOGLE_CLIENT_ID` | Google OAuth client ID |

## API Endpoints

### Auth
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login
- `POST /api/auth/google` - Google OAuth login
- `POST /api/auth/forgot-password` - Request password reset
- `PUT /api/auth/reset-password/:token` - Reset password
- `GET /api/auth/activate/:token` - Activate account
- `GET /api/auth/me` - Get current user

### Files
- `GET /api/files` - List files/folders
- `POST /api/files/upload` - Upload file
- `POST /api/files/folder` - Create folder
- `GET /api/files/download/:id` - Download file
- `DELETE /api/files/:id` - Delete file
- `GET /api/files/search` - Search files

## Author

Swayam Pawar — [@Swayam2706](https://github.com/Swayam2706)
