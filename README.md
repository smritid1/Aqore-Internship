# Aqore-Internship
# Convenience Store Management System

The Convenience Store Management System is a relational database project developed using Microsoft SQL Server (T-SQL).

The purpose of this project is to manage the daily operations of a convenience store, including customer management, product management, sales transactions, inventory tracking, invoice generation, and payment processing.

All monetary values are stored in US Dollars (USD).

The database focuses on maintaining data accuracy, establishing relationships between tables, enforcing business rules, and supporting realistic retail business operations.

---

## 2. Business Scenario

Imagine a newly established convenience store operating in the United States.

The store needs a database system to manage its customers, products, sales, invoices, payments, and inventory.

The business requires the following functionality:

- Customers should be able to purchase multiple products during a single store visit.
- Each purchase should generate one sales transaction.
- A single sales transaction can contain multiple product records.
- Each completed sale should generate one invoice.

---

## 6. Database Schema

The database consists of seven main tables.

| Table Name | Purpose |
|---|---|
| Customer | Stores customer information. |
| Product | Stores product details, prices and available stock. |
| Sales | Stores one record for each customer purchase. |
| SaleDetail | Stores individual products included in each sale. |
| Invoice | Stores invoice information generated for sales. |
| Payment | Stores customer payment transactions. |

### Relationship Explanation

- One customer can make multiple purchases.
- One sales transaction can contain multiple products.
- One product can appear in multiple sales transactions.
- Each sales transaction can generate only one invoice.
- One invoice can have multiple payment records.

---

## 8. Business Rules and Calculations

### 8.1 Sales Calculation

`Subtotal = SUM(Quantity × UnitPrice)`

### 8.2 Sales Tax Calculation

The sample database uses an illustrative sales tax rate of 8.25%.

`TaxAmount = Subtotal × SalesTaxRate`

### 8.3 Total Sales Amount

`TotalAmount = Subtotal + TaxAmount`

### 8.4 Product Line Total

`LineTotal = Quantity × UnitPrice`

### 8.5 Invoice Calculation

`GrandTotal = Subtotal + TaxAmount`

### 8.6 Payment Calculation

`TotalPaid = SUM(Completed Payments)`

`RemainingBalance = GrandTotal - TotalPaid`









# Staffing Agency Management System

The Staffing Agency Management System is a relational database project developed using Microsoft SQL Server (T-SQL).

The purpose of this project is to manage the operations of a US-based staffing agency that recruits employees and places them with client companies.

The database manages branch offices, clients, employees, job assignments and weekly timesheets.

It is designed to represent a realistic staffing agency business model, including employee employment history, client relationships, employee placements, hourly pay rates, client billing rates and weekly working hours.

All monetary values are stored in US Dollars (USD).

---

## 2. Business Scenario

Imagine a staffing agency operating across multiple states in the United States.

The agency has several branch offices. Each branch manages multiple client companies and employees.

The agency recruits employees and assigns them to different client organizations based on their job requirements.

An employee can work on one or more assignments over time.

Each assignment contains information about:

- The assigned employee.
- The client company.
- The job title.
- Assignment start and end dates.
- Employee pay rate.
- Client billing rate.

---

## 6. Database Schema

The database consists of five main tables.

| Table Name | Purpose |
|---|---|
| Branch | Stores staffing agency branch information. |
| Client | Stores client company information. |
| Employee | Stores employee personal and employment information. |
| Assignment | Stores employee placements with client companies. |
| Timesheet | Stores weekly working hours and approval information. |

---

## 8. Business Rules and Calculations

### 8.1 Employment Status

An employee is currently employed when:

`TermDate IS NULL`

If TermDate contains a date, the employee is considered terminated.

### 8.2 Assignment Status

An assignment is considered active when:

`EndDate IS NULL`

If EndDate contains a date, the assignment is considered completed.

### 8.4 Total Working Hours

`TotalHours = RegHours + OTHours`

### 8.5 Gross Pay Calculation

The employee receives their regular pay plus overtime compensation.

The project uses a simplified overtime multiplier of 1.5.

`GrossPay = (RegHours × PayRate) + (OTHours × PayRate × 1.5)`

### 8.6 Client Billing Calculation

The staffing agency charges the client based on the employee's BillRate.

`BilledAmount = (RegHours × BillRate) + (OTHours × BillRate × 1.5)`

### 8.7 Profit Calculation

The staffing agency's gross spread before other operating expenses is calculated as:

`Profit = BilledAmount - GrossPay`

### 8.8 Profit Margin Percentage

`MarginPct = (Profit / BilledAmount) × 100`

The margin percentage should be rounded to two decimal places.

### 8.9 Example Calculation

Suppose an employee has the following assignment:

| Column | Value |
|---|---:|
| PayRate | $20.00 |
| BillRate | $40.00 |
| RegHours | 40 |
| OTHours | 5 |

**Gross Pay:**

Regular Pay:

`40 × $20 = $800`

Overtime Pay:

`5 × $20 × 1.5 = $150`

Total Gross Pay:

`$800 + $150 = $950`

**Billed Amount:**

Regular Billing:

`40 × $40 = $1,600`

Overtime Billing:

`5 × $40 × 1.5 = $300`

Total Billed Amount:

`$1,600 + $300 = $1,900`

**Profit:**

`$1,900 - $950 = $950`

**Profit Margin:**

`($950 / $1,900) × 100 = 50.00%`

This represents the staffing agency's gross spread before other operating expenses.
