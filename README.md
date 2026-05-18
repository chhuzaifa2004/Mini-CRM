# Mini CRM Lead Manager

A complete Lead Management System built with the MERN stack.

## Tech Stack

- **Frontend**: React.js, React Router, Axios, Context API, Tailwind CSS, Recharts, Lucide-React.
- **Backend**: Node.js, Express.js, MongoDB (Mongoose), JWT, bcryptjs.
- **Database**: MongoDB (uses `mongodb-memory-server` in dev mode if no URI is provided).

## Features

- **Authentication**: JWT-based login and registration with password hashing.
- **Lead Management**: Complete CRUD functionality for leads.
- **Dashboard**: Real-time analytics and charts visualizing lead status.
- **Search & Filter**: Search leads by name, email, or phone, and filter by status.
- **Pagination**: Server-side pagination for efficient data handling.
- **Responsive Design**: Fully optimistic and responsive UI for mobile and desktop.

## Installation

1.  **Extract the project**:
    ```bash
    unzip project.zip
    cd project
    ```

2.  **Install dependencies**:
    ```bash
    npm install
    ```

3.  **Setup Environment Variables**:
    Create a `.env` file in the root directory and add the following:
    ```env
    MONGODB_URI=your_mongodb_uri
    JWT_SECRET=your_jwt_secret
    ```

4.  **Run Development Server**:
    ```bash
    npm run dev
    ```

5.  **Build for Production**:
    ```bash
    npm run build
    npm start
    ```

## API Endpoints

### Auth
- `POST /api/auth/register` - Register a user
- `POST /api/auth/login` - Login user
- `GET /api/auth/profile` - Get logged-in user profile (Private)

### Leads
- `GET /api/leads` - Get all leads with pagination (Private)
- `POST /api/leads/create` - Create a new lead (Private)
- `GET /api/leads/dashboard` - Get dashboard stats (Private)
- `PUT /api/leads/:id` - Update lead details (Private)
- `PATCH /api/leads/:id/status` - Update lead status (Private)
- `DELETE /api/leads/:id` - Delete a lead (Private)
