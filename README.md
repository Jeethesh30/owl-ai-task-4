# Basic REST API with Flask

This project is a simple RESTful API built using Flask and SQLite. It supports full CRUD (Create, Read, Update, Delete) operations for a sample resource.

## Features
- CRUD endpoints for managing items
- SQLite database integration
- Proper error handling and response messages

## Requirements
- Python 3.x
- Flask
- Flask SQLAlchemy

## Setup Instructions

1. **Install dependencies:**
   ```bash
   pip install Flask Flask-SQLAlchemy
   ```

2. **Run the API server:**
   ```bash
   python app.py
   ```

3. **The API will be available at:**
   - http://127.0.0.1:5000/

## API Endpoints

### Create Item
- **POST** `/items`
- **Body:** `{ "name": "Item Name", "description": "Item Description" }`
- **Response:** Created item object

### Get All Items
- **GET** `/items`
- **Response:** List of all items

### Get Single Item
- **GET** `/items/<id>`
- **Response:** Item object or error message

### Update Item
- **PUT** `/items/<id>`
- **Body:** `{ "name": "New Name", "description": "New Description" }`
- **Response:** Updated item object or error message

### Delete Item
- **DELETE** `/items/<id>`
- **Response:** Success or error message

## Error Handling
- Returns JSON error messages with appropriate HTTP status codes for invalid requests or missing resources.

## Testing the API
You can use tools like [Postman](https://www.postman.com/) or [curl](https://curl.se/) to test the endpoints.

**Example using curl:**
```bash
# Create an item
curl -X POST -H "Content-Type: application/json" -d '{"name":"Test","description":"A test item"}' http://127.0.0.1:5000/items

# Get all items
curl http://127.0.0.1:5000/items

# Get a single item
curl http://127.0.0.1:5000/items/1

# Update an item
curl -X PUT -H "Content-Type: application/json" -d '{"name":"Updated","description":"Updated desc"}' http://127.0.0.1:5000/items/1

# Delete an item
curl -X DELETE http://127.0.0.1:5000/items/1
```

You can use tools like [Thunder Client](https://www.thunderclient.com/), [Postman](https://www.postman.com/), or [curl](https://curl.se/) to test the endpoints.

### Thunder Client

You can import the following Thunder Client collection to test all endpoints easily:

1. Open Thunder Client in VS Code.
2. Go to the Collections tab and click "Import".
3. Paste the following JSON and import:

```json
{
   "client": "Thunder Client",
   "collectionName": "Flask API",
   "requests": [
      {
         "name": "Create Item",
         "method": "POST",
         "url": "http://127.0.0.1:5000/items",
         "body": {
            "type": "json",
            "raw": "{\n  \"name\": \"Test\",\n  \"description\": \"A test item\"\n}"
         }
      },
      {
         "name": "Get All Items",
         "method": "GET",
         "url": "http://127.0.0.1:5000/items"
      },
      {
         "name": "Get Single Item",
         "method": "GET",
         "url": "http://127.0.0.1:5000/items/1"
      },
      {
         "name": "Update Item",
         "method": "PUT",
         "url": "http://127.0.0.1:5000/items/1",
         "body": {
            "type": "json",
            "raw": "{\n  \"name\": \"Updated\",\n  \"description\": \"Updated desc\"\n}"
         }
      },
      {
         "name": "Delete Item",
         "method": "DELETE",
         "url": "http://127.0.0.1:5000/items/1"
      }
   ]
}
```

This will create a collection with all CRUD requests for your API.

---

---

Feel free to modify the resource model and endpoints as needed for your use case.
