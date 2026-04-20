# 🛒 Online Store API Design Lab

## 📌 Overview
This project defines a RESTful API design for an Online Store system. It includes resource planning, endpoint design, hierarchy structure, and HTTP status code mapping.

---

# ✅ Step 1: Conceptual Setup

## 📦 Subtask 1.1: Resource Identification

Primary resources for the Online Store API:

1. **Products**
   - Items available for sale
   - Example: laptops, phones, accessories

2. **Orders**
   - Customer purchase transactions

3. **Users**
   - Registered customers of the system

4. **Reviews**
   - Feedback given by users for products

---

## 🌐 Subtask 1.2: Base URI & Versioning

### Base URL Structure:


### Explanation:
- `api.onlinestore.com` → domain
- `/v1/` → versioning for backward compatibility
- Future updates can become `/v2/` without breaking existing clients

---

# 📖 Step 2: Read Operations (GET)

## 📦 Subtask 2.1: Get All Products


Returns a list of all available products.

---

## 🔍 Subtask 2.2: Get Single Product


Returns details of product with ID 101.

---

## 🎯 Subtask 2.3: Filtering, Sorting & Pagination


### Query Parameters:
- `category` → filter products by category
- `sort` → sort results (price_asc, price_desc)
- `limit` → number of results per page

---

# ✍️ Step 3: Write Operations

## 🧾 Subtask 3.1: Create Order (POST)
