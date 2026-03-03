# Movie API – Postman Automation Tests

## Overview

This is a portfolio project built to practice API test automation.  
It contains automated API tests for a Movie Catalog Web API using Postman,  
covering user authentication and full CRUD operations on movies.

---

## Collection Structure
```
Movie
├── Login and Authentication      [POST]
├── Create a New Movie            [POST]
├── List all Movies               [GET]
├── Edit the Last Movie           [PUT]
└── Delete the Edited Movie       [DELETE]
```

---

## Test Scenarios

### 1. Login and Authentication
- Sends user credentials (`email` + `password`)
- Validates status code is `200`
- Extracts JWT token and stores it as `{{token}}` collection variable

### 2. Create a New Movie
- Generates a random movie title using a pre-request script
- Validates status code is `200`
- Validates response message: `"Movie created successfully!"`

### 3. List all Movies
- Validates status code is `200`
- Validates response is an array with at least one item
- Saves the last movie ID as `{{lastMovieId}}`

### 4. Edit the Last Movie
- Uses `{{lastMovieId}}` to edit the correct movie
- Validates status code is `200`
- Validates response message: `"Movie edited successfully!"`

### 5. Delete the Edited Movie
- Uses `{{lastMovieId}}` to delete the correct movie
- Validates status code is `200`
- Validates response message: `"Movie deleted successfully!"`

---

## Collection Variables

| Variable | Description |
|---|---|
| `baseURL` | Base URL of the API |
| `token` | JWT token – auto-set after Login |
| `randomTitle` | Random movie title – auto-set before Create |
| `lastMovieId` | Last movie ID – auto-set after List all Movies |

---

## How to Run

1. Import `Movie.postman_collection.json` into Postman
2. Set the `baseURL` collection variable to your API address
3. Set valid credentials in the **Login and Authentication** request body
4. Run the full collection using the **Collection Runner** (in order)

> ⚠️ Run requests in order – each step depends on variables set by the previous one.

**Or run via Newman (CLI):**
```bash
newman run Movie.postman_collection.json -r htmlextra
```
> 📄 This generates a detailed HTML report in the `newman/` folder.

---

## Tools & Technologies

- Postman
- Newman + newman-reporter-htmlextra
- JavaScript (pre-request & test scripts)
- REST API
- JWT Authentication
