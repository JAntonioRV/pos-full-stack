# pos-full-stack
This project was developed by applying was learned in the "Full-Stack Developer" course.

---

## 1. Planned Tech Stack (Simple)

* **Front-end:** HTML, CSS, JavaScript (or React / Vue / Angular).
* **Back-end:** Node.js (Express), Python (Flask/FastAPI), or C# (.NET Web API).
* **Database:** PostgreSQL, SQL Server, MySQL, or SQLite.

---

## 2. Front-end Plan

The user interface will focus on speed and simplicity across 4 main views:

### Views / Screens
1. **Login:** Simple form to authenticate the cashier or administrator.
2. **Sales Screen (POS / Checkout):**
   * Search bar or product grid/list.
   * Shopping cart (add, remove, update item quantities).
   * Automatic calculation of subtotal, taxes (if applicable), and total.
   * "Pay / Complete Sale" button with payment method selection (cash/card) and change calculation.
3. **Product Management (CRUD):** Table to list products and a form to create, edit, or delete items (name, barcode/SKU, price, stock).
4. **Sales History:** Simple table showing completed sales with date, total amount, and an option to view the receipt/details.

### Key Front-end Tasks
* Set up navigation between views (e.g., sidebar or top navbar).
* Manage the shopping cart state in memory (add/remove/calculate totals).
* Connect views to the Back-end using `fetch` or `axios`.
* Add basic form validations and success/error alerts.

---

## 3. Back-end Plan

The server will handle business logic, data persistence, and expose a REST API.

### Minimal Database Schema
* **`users`**: `id`, `name`, `username`, `password_hash`, `role` (`admin` / `cashier`)
* **`products`**: `id`, `sku`, `name`, `price`, `stock`
* **`sales`**: `id`, `user_id`, `total`, `payment_method`, `created_at`
* **`sale_details`**: `id`, `sale_id`, `product_id`, `quantity`, `unit_price`, `subtotal`

### Core REST Endpoints
* **Auth:**
  * `POST /api/auth/login` — Validates credentials and returns a session token (e.g., JWT).
* **Products:**
  * `GET /api/products` — List all products (with optional search query).
  * `POST /api/products` — Create a new product.
  * `PUT /api/products/:id` — Update product details or stock.
  * `DELETE /api/products/:id` — Delete a product.
* **Sales:**
  * `POST /api/sales` — Register a new sale, save its details, and decrease product stock.
  * `GET /api/sales` — Retrieve the sales history.
  * `GET /api/sales/:id` — Get the detailed items of a specific sale.

### Key Back-end Tasks
* Initialize project structure and database connection.
* Implement password hashing and basic route authentication.
* Ensure stock validation and stock deduction happen inside a database transaction when completing a sale.
* Enable CORS so the Front-end can consume the API smoothly.

---

## 4. 4-Week Planned Timeline

* **Week 1: Setup & Database**
  * Set up Front-end and Back-end repositories/folders.
  * Create the database schema and insert sample/seed data.
* **Week 2: Products Module**
  * Build the Products API endpoints.
  * Build the Product Management (CRUD) view on the Front-end.
* **Week 3: Sales & Checkout (Core POS)**
  * Build the shopping cart and checkout flow on the Front-end.
  * Implement `POST /api/sales` with automatic stock deduction.
* **Week 4: History, Login & Final Polish**
  * Add basic Login and Sales History view.
  * Test the end-to-end flow, fix bugs, and prepare the course demo app.
