
## 🧑‍💻 Stock Management API – Workshop Guide

### 🚀 1. Setup Commands

```bash
# Step 1: Initialize project
npm init -y

# Step 2: Install dependencies
npm install express mongoose dotenv cors

# Step 3: Run the server
node server.js
```

Your app will run at:
👉 `http://localhost:3000`

---

### 📂 2. Folder Structure

```
stock-api/
├── server.js
├── package.json
├── models
├── routes
├── controllers
└── node_modules/

```

---

### 🔗 3. API Base URL

```
http://localhost:3000/api/stocks
```

---

### ⚙️ 4. CRUD Endpoints

| Method     | Endpoint          | Description           | Example Status           |
| :--------- | :---------------- | :-------------------- | :----------------------- |
| **POST**   | `/api/stocks`     | Create a new stock    | `201 Created`            |
| **GET**    | `/api/stocks`     | Get all stock items   | `200 OK`                 |
| **GET**    | `/api/stocks/:id` | Get stock by ID       | `200 OK / 404 Not Found` |
| **PUT**    | `/api/stocks/:id` | Update existing stock | `200 OK / 404 Not Found` |
| **DELETE** | `/api/stocks/:id` | Delete a stock        | `200 OK / 404 Not Found` |

---

### 📦 5. Sample JSON for Postman

#### ➕ Create Stock (POST)

**Endpoint:**
`POST http://localhost:3000/api/stocks`

**Body (JSON):**

```json
{
  "name": "Laptop Pro",
  "sku": "LP-001",
  "quantity": 10,
  "price": 950.50
}
```

---

#### 📋 Get All Stocks (GET)

**Endpoint:**
`GET http://localhost:3000/api/stocks`

**Response:**

```json
[
  {
    "id": 1,
    "name": "Laptop Pro",
    "sku": "LP-001",
    "quantity": 10,
    "price": 950.5,
    "lastUpdated": "2025-11-12T08:00:00.000Z"
  }
]
```

---

#### 🔍 Get One Stock (GET)

**Endpoint:**
`GET http://localhost:3000/api/stocks/1`

---

#### 🖊️ Update Stock (PUT)

**Endpoint:**
`PUT http://localhost:3000/api/stocks/1`

**Body (JSON):**

```json
{
  "quantity": 15,
  "price": 899.99
}
```

---

#### ❌ Delete Stock (DELETE)

**Endpoint:**
`DELETE http://localhost:3000/api/stocks/1`

**Response:**

```json
{
  "message": "Stock deleted successfully"
}
```

---

### 🧠 6. Notes for Workshop

* You can use **Postman** or **cURL** to test the API.
* Data is **stored in-memory**, so it resets when the server restarts.
* This setup is perfect for **learning API basics** before adding MongoDB later.

