# Run Tracker REST API
A simple **CRUD REST API** built with **Java** and **Spring Boot** for managing running activities.  
This project was created as a personal backend learning project to practice building RESTful services and working with HTTP requests.

## 🚀 Features

- Create a run
- Retrieve all runs
- Retrieve a run by ID
- Update a run
- Delete a run
- RESTful API design
- JSON request & response handling
- Tested using Postman

## 🛠️ Technologies Used

- Java
- Spring Boot
- Spring Web
- Maven
- REST APIs
- Postman (API testing)

## 📌 API Endpoints

| Method | Endpoint | Description |
|-------|---------|------------|
| GET | `/api/runs` | Get all runs |
| GET | `/api/runs/{id}` | Get a run by ID |
| POST | `/api/runs` | Create a new run |
| PUT | `/api/runs/{id}` | Update a run |
| DELETE | `/api/runs/{id}` | Delete a run |


## 🧪 Example Request (POST)

```json
{
  "title": "Wednesday Afternoon Run",
  "startedOn": "2022-12-12T15:00:12.49766",
  "completedOn": "2022-12-12T15:20:12.497678",
  "miles": 2,
  "location": "INDOOR"
}
