# Gee's Glow House

 Overview
**Gee's Glow House** is a sample e-commerce project focused on beauty products.  
This repository contains the **relational database schema** for the project, implemented in MySQL, including tables, relationships, constraints, and sample data.  

The database is designed to handle:

- User accounts (customers and admins)
- Product catalog with categories
- Inventory management
- Shopping carts and orders
- Payments
- Product reviews

---

## Database Schema

### Tables

1. **users** – Stores customer and admin information  
2. **addresses** – Stores shipping and billing addresses for users  
3. **categories** – Product categories (e.g., Skincare, Makeup, Haircare)  
4. **products** – Product details including name, description, price, and category  
5. **inventory** – Tracks stock levels for each product  
6. **carts** – Stores temporary shopping carts for users  
7. **cart_items** – Items added to each cart  
8. **orders** – Stores placed orders with references to user and address  
9. **order_items** – Individual products within an order  
10. **payments** – Payment information for orders  
11. **reviews** – Customer reviews for products  


## Features

- Fully normalized database (1NF, 2NF, 3NF, BCNF where applicable)  
- Relationships implemented using **foreign keys**  
- Constraints: `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`, and `CHECK`  
- Sample data included for testing  


## Setup Instructions

1. **Clone the repository**  
```bash
git clone https://github.com/LauraOtieno/Gee-s-Glow-house-DB-week-8
cd gees-glow-house
