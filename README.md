# 💊 Pharmacy-Drug-Management-Flask 🏪

A Python-based **Pharmacy Drug Management Web App** built with **Flask** and **SQLite**, where **customers browse and buy medicines** and **vendors add products and restock** their inventory — all from the browser.

This web app is built for **learning Flask web development**, **practicing a modular `core/` structure with SQLite**, and **understanding how a small pharmacy store works** (users, products, stock and orders), combining **two account types**, **input validation** and a **clean card-based UI**.

---

## 🧱 Project Structure

```bash
pharmacy-drug-management-flask/
│
├── assets/              # Screenshots & database schema
│   └── schema.sql       # SQLite schema
├── core/                # Core application logic
│   ├── __init__.py
│   ├── config.py        # Settings, validation limits & secret key
│   ├── database.py      # SQLite connection & table creation
│   ├── users.py         # Register, login & profile (customer / seller)
│   ├── products.py      # Add product, list products & restock
│   ├── orders.py        # Place order & order history
│   └── validators.py    # Phone, email, password, date, quantity & price checks
├── static/
│   ├── images/          # Icons & background images
│   ├── style.css        # App styling
│   └── app.js           # Numeric inputs, stock limit & product search
├── templates/           # HTML pages
│   ├── base.html
│   ├── index.html
│   ├── login.html
│   ├── register_customer.html
│   ├── register_seller.html
│   ├── home.html
│   ├── buy.html
│   ├── orders.html
│   ├── add_product.html
│   └── restock.html
├── main.py              # Flask application
├── sample_data.py       # Sample sellers, customers, products & orders
├── requirements.txt     # Project Dependencies
├── LICENSE              # Project license
└── README.md            # Project documentation
```

---

## ✨ Features

### 🛍️ Customer Side

- **Register** and **login** as a customer
- Home page with your **profile** (ID, address, phone, email)
- **Buy Medicines** page with product cards showing name, ID, manufacturer, mfg / expiry date, stock and price
- **Search** products by **name or manufacturer** (instant filter)
- **Order** any quantity up to the available stock
- **Orders** page with your complete order history (latest first)

### 🏪 Vendor (Seller) Side

- **Register** and **login** as a vendor
- Home page with your **store profile**
- **Add** a new product with manufacturer, manufacture date, expiry date, price and starting quantity
- **Restock** your products by adding more quantity
- **Orders** page showing every order placed on your products

### 🛡️ Smart Checks

- **Expired** medicines show an **Expired** button and cannot be bought
- Products with no stock show **Out Of Stock**
- Stock is reduced **only if enough quantity is available**
- Order total is calculated automatically (`quantity × price`)
- Order IDs start from **1000**
- Pages are **role-protected** — customers and vendors cannot open each other's pages

### 🔒 Validation & Security

- Passwords are stored as **hashes** (never as plain text)
- Required fields, **email**, **phone** (digits only, 10–15 digits) and **password** (minimum 4 characters, must match) checks
- Dates must use **YYYY-MM-DD** and **expiry must be after manufacture**
- Quantity and price must be **whole numbers** greater than 0 (with maximum limits)
- Numeric inputs accept **digits only** in the browser
- **Foreign keys** keep products, inventory and orders connected correctly

### 🧪 Sample Data

- `sample_data.py` fills the database with **2 vendors**, **3 customers**, **10 medicines** and **6 orders**
- Safe to run twice — existing users and products are skipped and orders are not repeated

---

## 🛠 Technologies Used

| Technology            | Purpose                                     |
| --------------------- | ------------------------------------------- |
| **Python 3**          | Core language                               |
| **Flask**             | Web framework (routes, sessions, flash)     |
| **SQLite (sqlite3)**  | Database                                    |
| **Werkzeug Security** | Password hashing and checking               |
| **Jinja2**            | HTML templates                              |
| **HTML / CSS**        | Pages and styling                           |
| **JavaScript**        | Product search, stock limit, numeric inputs |

---

## ▶️ How to Run

### 1️⃣ Clone the repository

```bash
git clone https://github.com/ShakalBhau0001/pharmacy-drug-management-flask.git
```

### 2️⃣ Enter the project directory

```bash
cd pharmacy-drug-management-flask
```

### 3️⃣ Install Dependencies

```bash
pip install flask
```

**OR**

```bash
pip install -r requirements.txt
```

### 4️⃣ (Optional) Add Sample Data

```bash
python sample_data.py
```

> ℹ️ The login password for **every sample user** is `1234`.

### 5️⃣ Running the Project

```bash
python main.py
```

Open the app in your browser:

```bash
http://127.0.0.1:5000
```

> ℹ️ The SQLite database file `pharmacy.db` is created automatically on the first run.

---

## ▶️ Usage

### Sample Data (`sample_data.py`)

```bash
Seller seller1 - Registered successfully, please login
Seller seller2 - Registered successfully, please login
Customer cust1 - Registered successfully, please login
Customer cust2 - Registered successfully, please login
Customer cust3 - Registered successfully, please login
Product P101 - Product added
...
Order cust1 P101 - Order placed
Order cust1 P105 - Order placed
...

Done. Login password for every sample user is 1234
```

### Sample Accounts

| Account Type | ID                        | Password |
| ------------ | ------------------------- | -------- |
| **Vendor**   | `seller1`, `seller2`      | `1234`   |
| **Customer** | `cust1`, `cust2`, `cust3` | `1234`   |

### Customer Flow

```bash
1. Open the app → Register As Customer → fill the form → Submit
2. Login → Account Type: Customer
3. BUY → search a medicine → enter quantity → Buy
4. ORDERS → see your order history
```

### Vendor Flow

```bash
1. Open the app → Register As Vendor → fill the form → Submit
2. Login → Account Type: Seller
3. ADD → fill product details → Add
4. RESTOCK → enter quantity → ReStock
5. ORDERS → see orders placed on your products
```

### Pages (Routes)

| Route                | Access    | Purpose                         |
| -------------------- | --------- | ------------------------------- |
| `/`                  | Everyone  | Landing page                    |
| `/login`             | Everyone  | Login (Customer / Seller)       |
| `/register/customer` | Everyone  | Customer registration           |
| `/register/seller`   | Everyone  | Vendor registration             |
| `/home`              | Logged in | Profile page                    |
| `/buy`               | Customer  | Browse and buy medicines        |
| `/orders`            | Logged in | Order history                   |
| `/seller/add`        | Seller    | Add a new product               |
| `/seller/restock`    | Seller    | Increase stock of your products |
| `/logout`            | Logged in | Logout                          |

---

## 📁 Supported Input

- **Account Types:** Customer and Seller (Vendor)
- **Phone Number:** Digits only, **10 to 15** digits
- **Password:** Minimum **4** characters
- **Dates:** `YYYY-MM-DD` (expiry date must be after the manufacture date)
- **Quantity:** Whole number from 1 to **100000**
- **Price:** Whole number from 1 to **1000000**
- **Database:** SQLite file `pharmacy.db` (created automatically)
- **Internet Connection:** Not required

> ⚠️ Set your own `SECRET_KEY` environment variable before using the app anywhere other than your own learning setup.

---

## ⚙️ How It Works

**1️⃣ Database Setup**

- On startup, `init_db()` creates five tables: `customer`, `seller`, `product`, `inventory` and `orders`
- Foreign keys are turned on for every connection
- The first order ID is set to **1000**

**2️⃣ Registration & Login**

- Form values are checked by `validators.py`
- Passwords are hashed with Werkzeug before saving
- After login, the user ID and account type are saved in the **session**, and every page checks the account type

**3️⃣ Adding & Restocking Products**

- Adding a product creates the product and its **inventory** row for the logged-in vendor
- Product ID and product name must be **unique**
- Restock adds quantity to the vendor's own inventory only

**4️⃣ Placing an Order**

- Product is checked for **expiry**
- Stock is reduced with a single guarded update (`quantity >= ordered quantity`)
- If enough stock is not available, nothing is changed
- On success, an order is saved with the total price and the current date and time

**5️⃣ Order History**

- Customers see the orders they placed
- Vendors see the orders placed on their products

---

## ⚠️ Common Errors

- **User already exists / Seller ID already exists** → Choose a different ID while registering
- **User does not exist / Invalid password** → Check the ID, password and the selected account type
- **Phone number must be 10 to 15 digits** → Enter digits only
- **Passwords do not match** → Re-enter both password fields
- **Invalid manufacture date / expiry date, use YYYY-MM-DD** → Use the date format `YYYY-MM-DD`
- **Expiry date must be after manufacture date** → Correct the dates
- **Product already exists, add a different product** → The product ID or product name is already used
- **Not enough stock available** → Order a smaller quantity or ask the vendor to restock
- **This medicine has expired** → Expired medicines cannot be ordered
- **Product not found in your inventory** → A vendor can restock only their own products
- **Port already in use** → Close the other app using port `5000`, or change the port in `main.py`

---

## 🌟 Future Enhancements

- **Cart** with multiple medicines in one order
- **Edit / delete** products for vendors
- **Low-stock and near-expiry alerts** for vendors
- **Prescription upload** for restricted medicines
- **Admin panel** to manage users and products
- **Payment** and **invoice (PDF)** generation
- Show **order status** (pending, delivered, cancelled)
- **Search and filter** on the orders page

---

## 📦 Related Projects

This repository focuses on a **small pharmacy store web app** implemented as a **Flask + SQLite learning project**.

The goal of this project is to:

- Understand how a **Flask** app is organized with routes, templates and sessions
- Practice a **modular `core/` structure** with a **SQLite** database
- Learn **role-based access**, **form validation** and **stock management**

For more advanced, security-focused CLI tools, check out:

> 🔗 **[CLI Projects](https://github.com/stars/ShakalBhau0001/lists/cli-projects)**

---

## ⚠️ Disclaimer

> This project is intended for **educational and learning purposes only**.

> _This is a demo application with sample data. It is not a real pharmacy system and must not be used for real medicines, prescriptions or payments. The app runs in Flask debug mode and uses a placeholder secret key by default — change them before hosting it anywhere public._

---

## 📸 Preview

### 1. **Sample Data Script**

![Sample Data Preview](assets/PDM-1.png)

### 2. **Landing Page**

![Landing Page Preview](assets/PDM-2.1.png)

### 3. **Register Customer**

![Register Customer Preview](assets/PDM-2.2.png)

### 4. **Customer Login (After Registration)**

![Customer Login Preview](assets/PDM-2.3.png)

### 5. **Customer Home (New Account)**

![Customer Home Preview](assets/PDM-2.4.png)

### 6. **Register Vendor**

![Register Vendor Preview](assets/PDM-2.5.png)

### 7. **Vendor Login (After Registration)**

![Vendor Login Preview](assets/PDM-2.6.png)

### 8. **Vendor Home (New Account)**

![Vendor Home Preview](assets/PDM-2.7.png)

### 9. **Customer Login**

![Customer Login Preview](assets/PDM-3.1.png)

### 10. **Customer Home**

![Customer Home Preview](assets/PDM-3.2.png)

### 11. **Buy Medicines**

![Buy Medicines Preview](assets/PDM-3.3.png)

### 12. **Customer Orders**

![Customer Orders Preview](assets/PDM-3.4.png)

### 13. **Vendor Login**

![Vendor Login Preview](assets/PDM-4.1.png)

### 14. **Vendor Home**

![Vendor Home Preview](assets/PDM-4.2.png)

### 15. **Add Product**

![Add Product Preview](assets/PDM-4.3.png)

### 16. **Restock**

![Restock Preview](assets/PDM-4.4.png)

### 17. **Vendor Orders**

![Vendor Orders Preview](assets/PDM-4.5.png)

---

## 🪪 Author

> **Creator: Shakal Bhau**

> **GitHub: [ShakalBhau0001](https://github.com/ShakalBhau0001)**

---

## ⭐ Support

If you like this project, consider giving it a ⭐ on GitHub!

---
