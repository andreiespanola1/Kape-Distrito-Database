# Kape Distrito Co. — Database System

A centralized, Third Normal Form (3NF) MySQL/MariaDB relational database built for **Kape Distrito Co.**, an 8-branch regional coffee shop chain. Created for **CS105 – Information Management**.

## Tables (`kape_distrito_db`)
* `branches` — Café locations and contact details
* `employees` — Staff roles, salaries, and branch assignments
* `customers` — Loyalty program members and points
* `suppliers` — Product vendors and contact info
* `products` — Menu items and unit prices
* `inventory` — Stock levels and reorder thresholds per branch
* `orders` — POS sales transactions and payment methods
* `orderdetails` — Itemized products and sale prices per order

## Setup (XAMPP / phpMyAdmin)
1. Start **Apache** and **MySQL** in XAMPP.
2. Open **phpMyAdmin** (`http://localhost/phpmyadmin`) and create a database named `kape_distrito_db`.
3. Open the **Import** tab, upload `KapeDistrito.sql`, and click **Go**.

## Team (Section CS105-7)
* Cameron Ken P. De Asis
* Andrei Dane M. Española
* Ethan James O. Sy Quimsiam
