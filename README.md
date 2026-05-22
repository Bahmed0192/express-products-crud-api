# Products CRUD API

A production-ready RESTful API for managing products, built with **Express**, **MongoDB**, and **Mongoose**.

## Features

- Full CRUD operations (Create, Read, Update, Delete)
- MongoDB with Mongoose ODM
- Input validation via Mongoose schema
- Proper HTTP status codes (200, 201, 404, 500)
- Environment variable configuration with dotenv

---

## Project Structure

```
products-crud-api/
├── models/
│   └── product.model.js   # Mongoose schema & model
├── routes/
│   └── product.routes.js   # Express CRUD routes
├── .env                    # Environment variables (not committed)
├── .env.example            # Template for .env
├── .gitignore
├── server.js               # App entry point
├── package.json
└── README.md
```

---

## Getting Started

### Prerequisites

- **Node.js** v16 or higher
- **MongoDB** running locally or a MongoDB Atlas connection string

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd products-crud-api
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Copy the example env file and edit it:

```bash
cp .env.example .env
```

Open `.env` and set your MongoDB connection string:

```
MONGO_URI=mongodb://localhost:27017/products-crud-api
PORT=5000
```

> **Tip:** For MongoDB Atlas, replace the URI with your Atlas connection string (e.g., `mongodb+srv://user:pass@cluster.mongodb.net/products-crud-api`).

### 4. Start the server

```bash
node server.js
```

You should see:

```
✅ Connected to MongoDB
🚀 Server is running on http://localhost:5000
```

---

## API Endpoints

Base URL: `http://localhost:5000`

| Method   | Endpoint          | Description         | Success Code |
| -------- | ----------------- | ------------------- | ------------ |
| `GET`    | `/products`       | Fetch all products  | 200          |
| `GET`    | `/products/:id`   | Fetch one product   | 200          |
| `POST`   | `/products`       | Create a product    | 201          |
| `PUT`    | `/products/:id`   | Update a product    | 200          |
| `DELETE` | `/products/:id`   | Delete a product    | 200          |

---

## Testing with Postman

### 1. Create a Product

- **Method:** `POST`
- **URL:** `http://localhost:5000/products`
- **Headers:** `Content-Type: application/json`
- **Body (raw JSON):**

```json
{
  "name": "Wireless Mouse",
  "price": 29.99,
  "description": "Ergonomic wireless mouse with USB receiver",
  "stock": 150
}
```

**Expected Response (201):**

```json
{
  "_id": "664e...",
  "name": "Wireless Mouse",
  "price": 29.99,
  "description": "Ergonomic wireless mouse with USB receiver",
  "stock": 150,
  "createdAt": "2026-05-22T12:00:00.000Z"
}
```

---

### 2. Get All Products

- **Method:** `GET`
- **URL:** `http://localhost:5000/products`

**Expected Response (200):** An array of product objects.

---

### 3. Get a Single Product

- **Method:** `GET`
- **URL:** `http://localhost:5000/products/<product_id>`

Replace `<product_id>` with an actual `_id` from the create response.

**Expected Response (200):** A single product object.

**If not found (404):**

```json
{
  "message": "Product not found"
}
```

---

### 4. Update a Product

- **Method:** `PUT`
- **URL:** `http://localhost:5000/products/<product_id>`
- **Headers:** `Content-Type: application/json`
- **Body (raw JSON):**

```json
{
  "price": 24.99,
  "stock": 200
}
```

**Expected Response (200):** The updated product object.

---

### 5. Delete a Product

- **Method:** `DELETE`
- **URL:** `http://localhost:5000/products/<product_id>`

**Expected Response (200):**

```json
{
  "message": "Product deleted successfully"
}
```

---

## Error Handling

All endpoints return a `500` status code with an error message if an unexpected server error occurs:

```json
{
  "message": "Failed to fetch products",
  "error": "Detailed error message here"
}
```

---

## License

ISC
