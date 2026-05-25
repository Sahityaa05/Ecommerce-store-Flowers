# 🌸 CanadaFlowers Database Model

> A complete relational database design for an online flower delivery store — built through reverse engineering of [canadaflowers.ca](https://www.canadaflowers.ca).

---

## 📌 Project Overview

This project presents a complete relational database design for an online flower delivery store, reverse-engineered from [canadaflowers.ca](https://www.canadaflowers.ca). By exploring the live website as a customer — browsing occasions and categories, viewing product details, going through the checkout flow, and observing the account creation and payment steps — the core data requirements were identified and translated into a formal, structured data model.

The database covers every major business domain of the store: user accounts with address books and reminders, a product catalog with flower compositions and category tagging, shopping carts, favourites, multi-recipient orders with per-item delivery details, payments, promo codes, gift cards, reward points, donations, and product reviews. Key design decisions include M:N junction tables for products-to-categories and products-to-flowers, weak entities for order items and cart items, mutually exclusive promo code and gift card usage per order, and a security-conscious approach that stores only payment type and status — never raw card details.

The ER diagram was built in ERDPlus and then converted into a relational schema, reviewed for naming clarity, and verified for correct primary and foreign key assignments. All tables were then analyzed for functional dependencies and confirmed to be in Third Normal Form (3NF), ensuring a clean, non-redundant design.

---

## 🗂️ Repository Structure

```
canadaflowers-db-model/
├── README.md
├── diagrams/
│   ├── ERD.png                  # Entity-Relationship Diagram
│   └── RelationalSchema.png     # Converted relational schema
├── sql/
│   ├── sample_data.sql          # Sample INSERT statements (5–10 records per table)
│   └── queries.sql              # Example SQL queries
└── docs/
    ├── business_rules.md        # Business rules and assumptions
    └── Assignment1_F25.pdf      # Original assignment brief
```

---

## 🧠 What's Modeled

The database covers the following core business domains:

| Domain | Key Entities |
|---|---|
| **Users** | User, Address, Address_Book, Reminder |
| **Products** | Product, Category, Flower, Product_Category, Product_Flower |
| **Shopping** | Cart, Cart_Item, Favourites |
| **Orders** | Order, Order_Item, Recipient, Delivery |
| **Payments** | Payment, Promo_Code, Gift_Card, Offer_Code |
| **Extras** | Donation, Review, Rewards |

---

## 🔑 Key Design Decisions

- **M:N Relationships** handled via junction tables (`Product_Category`, `Product_Flower`, `Favourites`)
- **Weak Entities** used for `Order_Item` (depends on `Order`) and `Cart_Item` (depends on `Cart`)
- **Payment details are not stored** — only payment type and status, for security
- **Derived attributes** like `Product_Final_Price` computed from base price and sale discount
- **One cart per user**, but unlimited order history
- Each **order item has its own recipient and delivery** — supporting multi-recipient orders
- **Promo code and gift card are mutually exclusive** per order

---

## 📐 ER Diagram

![ERD](diagrams/ERD.png)

Built with [ERDPlus](https://erdplus.com). The diagram includes:
- Entity types (regular, weak, associative)
- Attribute types (identifiers, derived, optional, multivalued)
- Relationship cardinalities on both sides

---

## 🗃️ Relational Schema

![Relational Schema](diagrams/RelationalSchema.png)

Auto-converted from the ER diagram using ERDPlus, then reviewed and refined for:
- Accurate primary key and foreign key assignments
- Clear, consistent naming conventions
- Logical table structure matching business rules

---

## 🧪 Sample SQL

### Sample Data (`sql/sample_data.sql`)
Includes 5–10 rows per table demonstrating realistic data for users, products, orders, and more.

### Example Queries (`sql/queries.sql`)

```sql
-- Most popular products by order frequency
SELECT oi.Product_ID, COUNT(*) AS total_orders
FROM Order_Item oi
GROUP BY oi.Product_ID
ORDER BY total_orders DESC;

-- Users ranked by reward points
SELECT First_Name, Last_Name, Rewards
FROM User
ORDER BY Rewards DESC;

-- Products with their categories
SELECT p.Product_Name, c.Category_Name
FROM Product p
JOIN Product_Category pc ON p.Product_ID = pc.Product_ID
JOIN Category c ON pc.Category_ID = c.Category_ID;
```

---

## 📋 Business Rules Summary

- A user can have **multiple addresses** (address book)
- A product can belong to **multiple categories** (M:N)
- Each product can include **multiple flowers** (M:N)
- An order can have **one promo code OR one gift card** (mutually exclusive)
- Each **order item has its own delivery** and recipient
- Users earn **reward points** from completed orders
- **Delivery dates must be today or later**
- Payment card details are **never stored**

Full rules documented in [`docs/business_rules.md`](docs/business_rules.md).

---

## ✅ Normalization

All tables were analyzed for:
- **Functional dependencies** between attributes
- **Normal form** classification (1NF → 2NF → 3NF)
- **Transitive dependency** elimination

All tables in the final schema are in **Third Normal Form (3NF)**.

---

## 🛠️ Tools Used

- [ERDPlus](https://erdplus.com) — ER diagram creation and schema conversion
- SQL (MySQL-compatible syntax)
- Markdown for documentation

---

## 📚 Course Context

**Course:** Database Management Systems  
**Assignment:** Assignment 1 — Data Modeling using ER Diagram and Relational Data Model  
**Topic:** Reverse-engineering a real e-commerce website into a full relational database design

---

## 👤 Author

<!-- Replace with your name and GitHub username -->
**Your Name**  
[github.com/yourusername](https://github.com/yourusername)
