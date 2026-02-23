# Startup Planet API

A RESTful API that provides comprehensive data about the world's most promising startups. Built with Node.js and Express, this API allows you to filter and search startup information across various industries, countries, and continents.

## 📋 API Endpoints

### Get All Startups
```
GET /api
```
Retrieve all startups with optional filtering via query parameters.

**Query Parameters:**
- `industry` - Filter by industry (e.g., "Renewable Energy")
- `country` - Filter by country (e.g., "Australia")
- `continent` - Filter by continent (e.g., "Oceania")
- `is_seeking_funding` - Filter by funding status (true/false)
- `has_mvp` - Filter by MVP status (true/false)

**Example:**
```
GET /api?industry=Technology&country=USA&is_seeking_funding=true
```

### Search by Field
```
GET /api/:field/:term
```
Search startups by a specific field and term.

**Path Parameters:**
- `field` - Allowed fields: `country`, `continent`, `industry`
- `term` - The search term

**Example:**
```
GET /api/country/Australia
GET /api/continent/Asia
GET /api/industry/FinTech
```

**Error Response:**
If an invalid field is used, you'll receive:
```json
{
  "message": "Search field not allowed. Please use only country, continent, industry"
}
```

## 🛠️ Technologies & Concepts

### Backend Stack
- **Express.js** - Lightweight, flexible web framework for Node.js
- **Node.js** - JavaScript runtime for server-side development
- **CORS** - Cross-Origin Resource Sharing for secure cross-domain requests

### Key Concepts Learned

#### 1. **REST API Design**
   - Understanding HTTP methods (GET in this project)
   - RESTful endpoint naming conventions
   - Query parameters vs path parameters
   - Proper HTTP status codes and error handling

#### 2. **Express.js Fundamentals**
   - Setting up an Express server
   - Creating and organizing routes
   - Middleware usage (CORS, routing)
   - Error handling with middleware
   - Router modules for better code organization

#### 3. **Architecture Patterns**
   - **MVC-like Structure** - Separating concerns with controllers, routes, and data
   - **Modular Code** - Using ES6 modules for better code organization and reusability
   - **Single Responsibility Principle** - Each file/function has one clear purpose

#### 4. **Data Handling**
   - Working with JavaScript objects and arrays
   - Array filtering methods (`.filter()`) for data querying
   - Case-insensitive searches using `.toLowerCase()`
   - Type conversion with `JSON.parse()` for query parameter booleans

#### 5. **Deployment & Production Readiness**
   - **Environment Variables** - Using `process.env.PORT` for flexibility across different environments
   - **Port Configuration** - Making the application configurable for different hosting platforms
   - **CORS Configuration** - Allowing cross-origin requests for frontend applications
   - **Render Deployment** - Setting up for serverless/containerized deployment platforms

#### 6. **Version Control & Project Setup**
   - ES6 Module System (`"type": "module"` in package.json)
   - npm scripts and package configuration
   - .gitignore for excluding unnecessary files
   - Clean project structure for scalability

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd Express-RESTAPI
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

The server will run on `http://localhost:8000` (or the port specified in your environment variables).

## 📦 Deployment on Render

### Steps to Deploy

1. **Push to GitHub**
   ```bash
   git add .
   git commit -m "Initial commit"
   git push origin main
   ```

2. **Connect to Render**
   - Go to [render.com](https://render.com)
   - Sign up or log in
   - Click "New +" and select "Web Service"
   - Connect your GitHub repository

3. **Configure the Service**
   - **Name**: Give your service a name
   - **Environment**: Select "Node"
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Plan**: Select Free or paid plan as needed

4. **Deploy**
   - Click "Create Web Service"
   - Render will automatically build and deploy your application
   - Your API will be available at `https://<your-service-name>.onrender.com`

### Key Deployment Configurations
- The application uses `process.env.PORT` which Render automatically sets
- CORS is already configured to accept requests from any origin
- No database setup required - works with in-memory data
- Build logs are accessible from the Render dashboard for debugging

## 🧪 Testing the API

### Using curl:
```bash
# Get all startups
curl http://localhost:8000/api

# Filter by country
curl http://localhost:8000/api?country=Australia

# Search by path parameters
curl http://localhost:8000/api/industry/FinTech
```

### Using a REST Client (Postman, Thunder Client, etc.):
1. Create a GET request
2. Use the endpoints listed above
3. Add query parameters or path parameters as needed
4. Send the request and view the JSON response

## 📝 Project Structure

```
Express-RESTAPI/
├── server.js              # Main server file & configuration
├── package.json           # Project dependencies & metadata
├── routes/
│   └── apiRoutes.js       # API route definitions
├── controllers/
│   ├── getAllData.js      # Handler for fetching & filtering all startups
│   └── getDataByPathParams.js  # Handler for path-based searches
├── data/
│   └── data.js            # Startup dataset
└── .gitignore             # Git ignore rules
```

## 💡 What I Learned

This project solidified my understanding of backend development with Node.js and Express. I learned how to structure a scalable REST API with proper separation of concerns, implement filtering and search functionality, handle CORS for frontend integration, and most importantly—how to make applications production-ready for deployment platforms like Render.

The deployment experience taught me that even simple applications need to be environment-agnostic, respecting configuration through environment variables and ensuring compatibility with containerized environments.

## 📄 License

ISC

## 👨‍💻 Author

Created as part of learning full-stack development with Scrimba.
