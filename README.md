
# JobFinder API

### Find your next opportunity.

A demo REST API for job opportunities, companies, categories, and skills.

Built with **Node.js** and **JSON Server**, JobFinder API provides structured sample data and RESTful endpoints for learning, testing, and frontend development.

> **Note:** This project contains fictional companies and job listings for demonstration purposes only. They are not real job opportunities.

---

## About the Project

JobFinder API is a REST API project designed to simulate a job search platform.

It provides developers with structured data and endpoints to practice API integration, HTTP requests, filtering, searching, sorting, and pagination.

## Features

- RESTful API endpoints
- 50 fictional job listings
- 15 fictional companies
- 9 job categories
- 30 skills
- Filter jobs by category, experience, location, and work mode
- Search jobs by title
- Sort jobs by title
- Pagination support
- CRUD operations for jobs
- JSON-based data storage
- Postman testing support

## Technologies

- Node.js
- JSON Server
- JavaScript
- REST API
- Postman

## API Resources

| Resource | Endpoint | Description |
|---|---|---|
| Jobs | `/jobs` | Get all job listings |
| Companies | `/companies` | Get all companies |
| Categories | `/categories` | Get all job categories |
| Skills | `/skills` | Get all skills |


## Live Demo

**Live API:** https://jobfinder-api-lxtg.onrender.com/

### Live Endpoints

- [Jobs](https://jobfinder-api-lxtg.onrender.com/jobs)
- [Companies](https://jobfinder-api-lxtg.onrender.com/companies)
- [Categories](https://jobfinder-api-lxtg.onrender.com/categories)
- [Skills](https://jobfinder-api-lxtg.onrender.com/skills)

### Example Requests

```http
GET /jobs
GET /jobs/1
GET /companies
GET /categories
GET /skills
```

## Documentation

For detailed API documentation, including:

- Available endpoints
- HTTP methods
- Query parameters
- Filtering and searching
- Sorting and pagination
- Request and response examples
- CRUD operations

See [API Documentation](docs/API_DOCUMENTATION.md).

## Installation & Setup

### 1. Clone the repository

```bash
git clone  https://github.com/sholeheshimova/JobFinder-API.git
```

### 2. Navigate to the project folder

```bash
cd JobFinder-API
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the development server

```bash
npm run dev
```

The API will be available at:

http://localhost:3000


## Author

**Shola Heshimova**

Frontend Developer

- GitHub: [Shola Heshimova](https://github.com/sholeheshimova)