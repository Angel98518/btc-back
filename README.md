# TAO AI - Data Management System

A full-stack data management application built with React and Express + MongoDB.

## Features

### Authentication
- **Sign In Page**: Password-protected access (Password: "I am crazy")
- Persistent authentication using localStorage

### Data Management
- **Create Entry Form**: Input fields for:
  - Date selector
  - Text area (data field)
  - REG field
  - Cold Key
  - Hot Key
  - UID
  - Number
- **History Table**: Displays all entries with:
  - ID
  - Date
  - Data preview
  - Status (Active/Inactive - default: active)
  - REG
  - Paid (default: 0)
  - Actions (More Details, Delete)
- **Edit Modal**: Click "More Details" to edit any entry

## Tech Stack

### Frontend
- React 18
- Axios for API calls
- CSS3 with modern gradient designs

### Backend
- Node.js
- Express.js
- MongoDB with Mongoose
- CORS enabled

## Installation

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (installed locally or use MongoDB Atlas)

### Setup Instructions

1. **Install Backend Dependencies**
```bash
npm install
```

2. **Install Frontend Dependencies**
```bash
cd client
npm install
cd ..
```

3. **Configure Environment Variables**

Edit the `.env` file in the root directory (already created):
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/tao-management
```

If using MongoDB Atlas, replace with your connection string.

4. **Start MongoDB**

Make sure MongoDB is running on your system:
```bash
# On Windows
net start MongoDB

# On Mac/Linux
sudo systemctl start mongod
```

## Running the Application

### Option 1: Run Frontend and Backend Separately

**Terminal 1 - Backend:**
```bash
npm start
```

**Terminal 2 - Frontend:**
```bash
cd client
npm start
```

### Option 2: Run Both Concurrently (after installing concurrently)
```bash
npm run dev
```

The application will open at:
- Frontend: http://localhost:3000
- Backend: http://localhost:5000

## Usage

1. **Sign In**: Enter the password "I am crazy" to access the system
2. **Create Entry**: Fill in all fields in the form and click "Create Entry"
3. **View History**: All entries appear in the table below
4. **Edit Entry**: Click "More Details" to open the edit modal
5. **Delete Entry**: Click "Delete" to remove an entry
6. **Sign Out**: Click "Sign Out" to return to the login page

## Project Structure

```
tao-management/
├── client/                 # React frontend
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── components/
│   │   │   ├── SignIn.js
│   │   │   ├── SignIn.css
│   │   │   ├── DataManagement.js
│   │   │   ├── DataManagement.css
│   │   │   ├── EditModal.js
│   │   │   └── EditModal.css
│   │   ├── App.js
│   │   ├── App.css
│   │   ├── index.js
│   │   └── index.css
│   └── package.json
├── server/                 # Express backend
│   ├── models/
│   │   └── DataEntry.js
│   ├── routes/
│   │   └── dataRoutes.js
│   └── server.js
├── package.json
└── README.md
```

## API Endpoints

- `GET /api/data` - Get all entries
- `GET /api/data/:id` - Get single entry
- `POST /api/data` - Create new entry
- `PUT /api/data/:id` - Update entry
- `DELETE /api/data/:id` - Delete entry
- `GET /api/health` - Health check

## Default Values

- **Status**: active
- **Paid**: 0

## Notes

- All form fields are required
- Form clears automatically after successful creation
- Data is sorted by creation date (newest first)
- Authentication persists across browser sessions
- Responsive design works on mobile and desktop

## Deployment

For production deployment to Railway.app, see the [Deployment Guide](DEPLOYMENT.md).

## License

ISC

