
# FastAPI CRUD Crash Course

A simple and clean implementation of CRUD operations using FastAPI.

## 🚀 Features

- **Create** new items
- **Read** all items or single item
- **Update** existing items
- **Delete** items
- Simple in-memory storage
- Automatic API documentation

## 📦 Installation

1. Clone the repository:
git clone https://github.com/7skaliahmed07/FastAPI-Basic.git


2. Install dependencies:

pip install fastapi uvicorn


## 🏃‍♂️ Running the Server

uvicorn main:app --reload

The server will start at `http://localhost:8000`

## 📖 API Documentation

Once running, check out the automatic docs:
- **Swagger UI**: http://localhost:8000/docs
- **ReDoc**: http://localhost:8000/redoc

## 🎯 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/items/` | Create a new item |
| GET | `/items/` | Get all items |
| GET | `/items/{id}` | Get a specific item |
| PUT | `/items/{id}` | Update an item |
| DELETE | `/items/{id}` | Delete an item |

## 📋 Item Structure

json
{
  "id": 1,
  "name": "Laptop",
  "description": "Gaming laptop",
  "price": 999.99,
  "tags": ["electronics", "gaming"]
}


## 💡 Example Usage

### Create an item

curl -X POST "http://localhost:8000/items/" \
     -H "Content-Type: application/json" \
     -d '{"id":1,"name":"Laptop","price":999.99,"tags":["electronics"]}'


### Get all items

curl "http://localhost:8000/items/"


### Get specific item

curl "http://localhost:8000/items/1"


### Update item

curl -X PUT "http://localhost:8000/items/1" \
     -H "Content-Type: application/json" \
     -d '{"id":1,"name":"Gaming Laptop","price":1299.99,"tags":["electronics","gaming"]}'


### Delete item

curl -X DELETE "http://localhost:8000/items/1"


## 🛠️ Technologies Used

- **FastAPI** - Modern, fast web framework
- **Pydantic** - Data validation using Python type annotations
- **Uvicorn** - ASGI server for running FastAPI

## 📝 Notes

- Data is stored in memory and will reset when the server restarts
- For production use, replace the in-memory storage with a database
- This is a minimal example for learning purposes

## 🤝 Contributing

Feel free to submit issues and enhancement requests!

## 📄 License

This project is open source and available under the [MIT License](LICENSE).