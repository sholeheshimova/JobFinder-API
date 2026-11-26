
# JobFinder API

**Find your next opportunity.**

JobFinder API is a demo REST API that provides sample job opportunities, companies, categories, and skills.

This API is built with JSON Server and is designed for learning and testing REST API operations.

> **Note:** All job listings and company information are fictional demo data. They do not represent real job openings or companies.

## Base URL

```text
http://localhost:3000
```

## Available Resources

| Resource | Description | Total |
|---|---|---:|
| jobs | Job listings | 50 |
| companies | Company information | 15 |
| categories | Job categories | 9 |
| skills | Required skills | 30 |

## Technologies

- Node.js
- JSON Server
- REST API
- Postman



## API Endpoints

### 1. Jobs

| Method | Endpoint | Description |
|---|---|---|
| GET | /jobs | Get all jobs |
| GET | /jobs/:id | Get a single job |
| POST | /jobs | Create a new job |
| PUT | /jobs/:id | Update an existing job |
| DELETE | /jobs/:id | Delete a job |

### 2. Companies

| Method | Endpoint | Description |
|---|---|---|
| GET | /companies | Get all companies |
| GET | /companies/:id | Get a single company |

### 3. Categories

| Method | Endpoint | Description |
|---|---|---|
| GET | /categories | Get all categories |
| GET | /categories/:id | Get a single category |

### 4. Skills

| Method | Endpoint | Description |
|---|---|---|
| GET | /skills | Get all skills |
| GET | /skills/:id | Get a single skill |




## Query Parameters

### 1. Filtering

Filter jobs by category, experience, work mode, job type or location.

**Examples:**

```http
GET /jobs?categoryId=1
GET /jobs?experience=Junior
GET /jobs?workMode=Remote
GET /jobs?jobType=Internship
GET /jobs?location=Baku
```

### 2. Search

Search jobs by title.

```http
GET /jobs?title:contains=Frontend
```

### 3. Sorting

Sort jobs by title.

**Ascending order:**

```http
GET /jobs?_sort=title
```

**Descending order:**

```http
GET /jobs?_sort=-title
```

### 4. Pagination

Divide jobs into multiple pages.

```http
GET /jobs?_page=1&_per_page=10
```

**Parameters:**

| Parameter | Description |
|---|---|
| _page | Current page number |
| _per_page | Number of items per page |

### 5. Combined Queries

Multiple query parameters can be used together.

```http
GET /jobs?categoryId=1&experience=Junior
```

Search and sorting can also be combined:

```http
GET /jobs?title:contains=React&_sort=title
```



## Request & Response Examples

### 1. Create a Job

**Method:** POST

**Endpoint:**
```http
POST /jobs
```

**Request Body:**

```json
{
  "title": "Junior React Developer",
  "companyId": 3,
  "categoryId": 1,
  "location": "Baku",
  "jobType": "Full-time",
  "workMode": "Hybrid",
  "experience": "Junior",
  "salary": {
    "min": 700,
    "max": 1200,
    "currency": "AZN"
  },
  "skillIds": [3, 4, 5],
  "description": "A fictional junior React developer vacancy.",
  "requirements": [
    "JavaScript knowledge",
    "React fundamentals"
  ],
  "benefits": [
    "Mentorship",
    "Flexible working hours"
  ],
  "postedAt": "2026-11-26",
  "deadline": "2026-12-26",
  "isActive": true,
  "isDemo": true,
  "applicationUrl": null
}
```

**Success Response:**

```http
201 Created
```

### 2. Get a Job

**Method:** GET

**Endpoint:**
```http
GET /jobs/:id
```

**Success Response:**

```http
200 OK
```

Returns the requested job object.

### 3. Update a Job

**Method:** PUT

**Endpoint:**
```http
PUT /jobs/:id
```

**Success Response:**

```http
200 OK
```

Replaces the existing job data with the submitted object.

### 4. Delete a Job

**Method:** DELETE

**Endpoint:**
```http
DELETE /jobs/:id
```

**Success Response:**

```http
200 OK
```

Deletes the selected job.



## Important Notes

- This API contains fictional demo data.
- The API is built for educational and testing purposes.
- All requests use JSON format where applicable.
- POST creates a new resource.
- PUT replaces an existing resource.
- DELETE removes a resource.

## Author

JobFinder API — Find your next opportunity.
