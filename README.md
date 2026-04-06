# Full Stack Background Removal App

A modern full-stack web application for removing image backgrounds with AI-powered processing. Users can upload images, process them to remove backgrounds, and purchase credits for additional processing.

## 📋 Project Overview

This application provides a seamless user experience for background removal with features including:
- User authentication and account management
- Image upload and processing
- Credit-based payment system
- Real-time progress tracking
- Responsive design for all devices

## 🏗️ Project Structure

```
bg-removal/
├── client/                 # React frontend application
│   ├── src/
│   │   ├── components/     # Reusable React components
│   │   │   ├── BgSlider.jsx       # Background removal slider component
│   │   │   ├── Footer.jsx         # Footer component
│   │   │   ├── Header.jsx         # Header/Hero section
│   │   │   ├── Navbar.jsx         # Navigation bar
│   │   │   ├── Steps.jsx          # Steps/Instructions component
│   │   │   ├── Testimonials.jsx   # User testimonials section
│   │   │   └── Upload.jsx         # Image upload form
│   │   ├── pages/          # Page components
│   │   │   ├── Home.jsx           # Home landing page
│   │   │   ├── Result.jsx         # Image result display page
│   │   │   ├── BuyCredit.jsx      # Credit purchase page
│   │   │   └── Verify.jsx         # Email verification page
│   │   ├── context/        # App context management
│   │   │   └── AppContext.jsx     # Global app state
│   │   ├── assets/         # Static assets
│   │   │   └── assets.js          # Asset imports/exports
│   │   ├── App.jsx                # Root app component
│   │   ├── main.jsx               # React app entry point
│   │   └── index.css              # Global styles
│   ├── public/             # Public static files
│   ├── vite.config.js      # Vite configuration
│   ├── tailwind.config.js  # Tailwind CSS configuration
│   ├── eslint.config.js    # ESLint configuration
│   ├── postcss.config.js   # PostCSS configuration
│   └── vercel.json         # Vercel deployment config
└── server/                 # Node.js backend API
    ├── controllers/        # Business logic
    │   ├── imageController.js      # Image processing logic
    │   └── UserController.js       # User management logic
    ├── models/            # Database models
    │   ├── userModel.js            # User schema
    │   └── transactionModel.js     # Transaction schema
    ├── routes/            # API routes
    │   ├── userRoutes.js           # User authentication endpoints
    │   └── imageRoutes.js          # Image processing endpoints
    ├── middlewares/       # Custom middlewares
    │   ├── auth.js                 # JWT authentication
    │   └── multer.js               # File upload handling
    ├── configs/           # Configuration files
    │   └── mongodb.js              # MongoDB connection
    ├── server.js          # Express server entry point
    └── vercel.json        # Vercel deployment config
```

## 🛠️ Tech Stack

### Frontend
- **React** - UI library
- **Vite** - Build tool and dev server
- **Tailwind CSS** - Utility-first CSS framework
- **Context API** - State management

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Multer** - File upload handling

## 🧩 Frontend Components

### Components Folder (`client/src/components/`)

| Component | Purpose | Props |
|-----------|---------|-------|
| **Navbar.jsx** | Navigation bar with links and user menu | `isLoggedIn`, `onLogout` |
| **Header.jsx** | Hero/header section with title and CTA | `onUploadClick` |
| **Upload.jsx** | Image upload form with drag-and-drop | `onUpload`, `isProcessing` |
| **BgSlider.jsx** | Before/after image comparison slider | `beforeImage`, `afterImage` |
| **Steps.jsx** | Process steps/instructions component | - |
| **Testimonials.jsx** | User testimonials carousel | `testimonials` |
| **Footer.jsx** | Footer with links and copyright | - |

### Pages Folder (`client/src/pages/`)

| Page | Route | Purpose | Features |
|------|-------|---------|----------|
| **Home.jsx** | `/` | Landing/home page | Hero, upload section, features, testimonials |
| **Result.jsx** | `/result/:id` | Image processing result display | Before/after comparison, download button, quality selector |
| **BuyCredit.jsx** | `/buy-credit` | Credit purchase page | Payment options, credit packages, transaction history |
| **Verify.jsx** | `/verify/:token` | Email verification page | Token validation, welcome message, redirect to home |

### Context (`client/src/context/`)

- **AppContext.jsx** - Global state management for:
  - User authentication state
  - Current user data
  - Processing status
  - Credit balance
  - Processed images list

## 🔧 Backend File Structure

### Controllers (`server/controllers/`)

- **imageController.js** - Handles:
  - Image upload processing
  - Background removal API calls
  - Image format conversion
  - Quality settings

- **UserController.js** - Handles:
  - User registration/login
  - Email verification
  - Profile updates
  - Credit management
  - Purchase transactions

### Models (`server/models/`)

- **userModel.js** - User document schema:
  - Email, password, name
  - Credits balance
  - Account status
  - Registration date

- **transactionModel.js** - Transaction document schema:
  - Transaction ID
  - User reference
  - Amount and credits purchased
  - Payment status
  - Date/timestamp

### Routes (`server/routes/`)

- **userRoutes.js** - User-related endpoints:
  - `POST /register` - User registration
  - `POST /login` - User login
  - `GET /profile` - Get user profile
  - `POST /verify` - Email verification
  - `PUT /update` - Update profile

- **imageRoutes.js** - Image processing endpoints:
  - `POST /remove-bg` - Remove background from image
  - `GET /history` - Get processing history
  - `GET /:id` - Get specific image details
  - `DELETE /:id` - Delete processed image

### Middlewares (`server/middlewares/`)

- **auth.js** - JWT authentication middleware:
  - Token validation
  - User verification
  - Protected route handling

- **multer.js** - File upload middleware:
  - File validation
  - Size limits
  - Storage configuration
  - Accepted file types



### Prerequisites
- Node.js (v14 or higher)
- npm or yarn
- MongoDB Atlas account (or local MongoDB)

### Backend Setup

1. Navigate to the server directory:
```bash
cd server
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file with the following variables:
```
MONGODB_URI=your_mongodb_connection_string
PORT=5000
JWT_SECRET=your_jwt_secret
CLOUDINARY_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_cloudinary_key
CLOUDINARY_API_SECRET=your_cloudinary_secret
```

4. Start the server:
```bash
npm start
```

### Frontend Setup

1. Navigate to the client directory:
```bash
cd client
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env.local` file with the following variable:
```
VITE_API_URL=http://localhost:5000
```

4. Start the development server:
```bash
npm run dev
```

## 🚀 Running the Application

1. **Terminal 1** - Start the backend server:
```bash
cd server
npm start
```

2. **Terminal 2** - Start the frontend development server:
```bash
cd client
npm run dev
```

The application will be available at `http://localhost:5173` (Vite default port)

## 📝 Available Scripts

### Server
- `npm start` - Start the production server
- `npm run dev` - Start the development server with nodemon

### Client
- `npm run dev` - Start the development server
- `npm run build` - Build for production
- `npm run preview` - Preview the production build
- `npm run lint` - Run ESLint

## 🔑 Key Features

### Authentication
- User registration and login
- JWT-based authentication
- Secure password handling

### Image Processing
- Upload images in multiple formats
- AI-powered background removal
- Download processed images

### Credit System
- Track user credits
- Purchase additional credits
- Transaction history

### User Interface
- Responsive design
- Dark/Light mode support
- Real-time feedback

## 📚 API Endpoints

### User Routes (`/api/users`)
- `POST /register` - Register a new user
- `POST /login` - Login user
- `GET /profile` - Get user profile
- `PUT /update` - Update user information

### Image Routes (`/api/images`)
- `POST /remove-bg` - Process image for background removal
- `GET /history` - Get user's processing history
- `DELETE /:id` - Delete a processed image

## 🔐 Authentication

The application uses JWT (JSON Web Tokens) for authentication. Include the token in the Authorization header:
```
Authorization: Bearer <token>
```

## 💳 Credit System

- Users start with a certain number of free credits
- Each background removal consumes credits
- Users can purchase additional credits
- Transactions are logged in the database

## 🌐 Deployment

### Frontend (Vercel)
- Configuration is in `client/vercel.json`
- Push to GitHub and connect with Vercel for auto-deployment

### Backend
- Configuration is in `server/vercel.json`
- Deploy to Heroku, Railway, or other Node.js hosting platforms

## 🐛 Troubleshooting

### Port Already in Use
If port 5000 is already in use, change it in `.env`:
```
PORT=5001
```

### Database Connection Error
- Verify MongoDB connection string in `.env`
- Ensure MongoDB service is running (for local setup)
- Check network access in MongoDB Atlas (if using cloud)

### CORS Issues
- Verify `VITE_API_URL` in frontend `.env.local`
- Check CORS configuration in server

## 📄 License

This project is open source and available under the MIT License.

## 👥 Contributing

Contributions are welcome! Please follow these steps:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📧 Support

For issues or questions, please open an issue on the GitHub repository.

---

**Happy Background Removing! 🎨**
