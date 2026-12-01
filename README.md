# Kape Distrito Co. — Relational Database Design & Implementation

A centralized, Third Normal Form (3NF) relational database system designed for **Kape Distrito Co.**, a regional specialty café chain operating **8 branches** across Metro Manila, Rizal, Cavite, and Bulacan. Developed as a Final Project for **CS105 – Information Management**.

---

## Project Overview

Disconnected branch spreadsheets cause delayed low-stock alerts, duplicated customer loyalty points across stores, and slow manual sales reporting. This project replaces fragmented tracking with a single source of truth that unifies **customer ordering**, **per-branch inventory control**, **supplier purchasing**, and **staff management** across 4 product lines and 1 unified loyalty program.

### Key Features
* **Normalized 3NF Schema (8 Tables):** Eliminates repeating groups, partial dependencies, and transitive dependencies while dynamically computing order line totals via SQL.
* **Referential Integrity Enforcement:** Uses `RESTRICT` (via default `ON DELETE NO ACTION` / `ON UPDATE CASCADE`) to safeguard historical receipts, `CASCADE` on junction tables to prevent orphaned records, and `SET NULL` on `orders.customer_id` to support frictionless walk-in cash sales.
* **Role-Based Access Control (RBAC):** Enforces the principle of least privilege across four operational roles (`Administrator`, `Branch Manager`, `Sales Staff`, and `Inventory Manager`).
* **Defense-in-Depth Security:** Combines 90-day password rotation and MFA, TLS in transit, AES-256 encryption at rest (including salary column protection), nightly encrypted off-site backups, and weekly audit log reviews.

---

## Database Schema (`kape_distrito_db`)

| Table | Type | Description |
| :--- | :--- | :--- |
| **`branches`** | Core Entity | Stores branch locations, addresses, cities/provinces, contact numbers, and opening dates. |
| **`employees`** | Core Entity | Tracks staff assignments per branch, roles/positions, contact details, hire dates, and salaries. |
| **`customers`** | Core Entity | Manages registered loyalty members, contact information, registration dates, and point balances. |
| **`suppliers`** | Core Entity | Maintains vendor contact persons, emails, phone numbers, and warehouse addresses. |
| **`products`** | Catalog | Standardized menu and retail catalog linked to suppliers with `CHECK (unit_price > 0)`. |
| **`inventory`** | Associative (M:N) | Composite-key junction table (`branch_id`, `product_id`) tracking real-time stock and reorder thresholds per store. |
| **`orders`** | Transaction | Logs POS sales headers, cashier (`employee_id`), optional loyalty member (`customer_id`), timestamp, and payment method. |
| **`orderdetails`** | Associative (M:N) | Composite-key junction table (`order_id`, `product_id`) storing item quantities and historical `price_at_sale`. |

---

## Quick Setup (XAMPP / phpMyAdmin)

1. Start **Apache** and **MySQL** in the XAMPP Control Panel.
2. Open **phpMyAdmin** at `http://localhost/phpmyadmin`.
3. Create a new database named **`kape_distrito_db`** (collation: `utf8mb4_general_ci`).
4. Select **`kape_distrito_db`**, open the **Import** tab, upload **`KapeDistrito.sql`**, and click **Go** to build all 8 tables, foreign keys, constraints, and sample records.

---

## Repository Contents

* `KapeDistrito.sql` — Full MariaDB/MySQL DDL schema, constraints, indexes, and sample seed data.
* `docs/` — Business database design proposal deck, Crow's Foot ERD diagram, and CRUD demonstration scripts.

---

## Project Team (Section CS105-7)

* **Cameron Ken P. De Asis** — Relational Schema, 3NF Normalization & Security Architecture
* **Andrei Dane M. Española** — Business Proposal, Functional Requirements & Conceptual ERD Modeling
* **Ethan James O. Sy Quimsiam** — MySQL/MariaDB Implementation & Live CRUD Demonstration
