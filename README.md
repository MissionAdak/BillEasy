<div align="center">

<img src="docs/images/banner.jpg" alt="BillEasy Banner" width="100%" />

# BillEasy

**Offline-First, Multi-Tenant Android Point of Sale (POS), Retail Billing & Inventory Management System**

[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com)
[![Language](https://img.shields.io/badge/Language-Java%2011-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![Min SDK](https://img.shields.io/badge/Min%20SDK-24%20(Android%207.0)-1E293B?style=for-the-badge)](#tech-stack--requirements)
[![Target SDK](https://img.shields.io/badge/Target%20SDK-34%20(Android%2014)-2563EB?style=for-the-badge)](#tech-stack--requirements)
[![Database](https://img.shields.io/badge/Database-SQLite%20Multi--Tenant-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](#database-schema)
[![Build](https://img.shields.io/badge/Gradle-Kotlin%20DSL-02303A?style=for-the-badge&logo=gradle&logoColor=white)](#getting-started)

<p align="center">
  <a href="#overview">Overview</a> •
  <a href="#key-features">Features</a> •
  <a href="#system-architecture">Architecture</a> •
  <a href="#authentication--multi-tenancy">Multi-Tenancy</a> •
  <a href="#pos-billing-engine">Billing Engine</a> •
  <a href="#database-schema">Database Schema</a> •
  <a href="#project-structure">Project Structure</a> •
  <a href="#getting-started">Getting Started</a>
</p>

</div>

---

## Overview

**BillEasy** is a lightweight, native Android application built in **Java** that empowers small-to-medium retail business owners, shopkeepers, and store managers with a reliable **Point of Sale (POS)**, **retail billing**, and **real-time inventory management** system — operating **100% offline** with zero external server dependencies.

Unlike traditional desktop POS and ERP systems that require costly hardware and continuous internet connectivity, BillEasy delivers a fast, mobile-first experience directly on an Android device. Its defining architectural feature is **Dynamic Per-User Database Multi-Tenancy**: each registered store account is provisioned its own isolated SQLite database (`Billeasy_<username>.db`), ensuring complete data separation and confidentiality even when multiple shopkeepers share a single device.

---

## Key Features

| Module | Capabilities |
| :--- | :--- |
| **Authentication & Multi-Tenancy** | User registration & login, duplicate username prevention, persistent session management (`SharedPreferences`), and dynamic per-user SQLite database provisioning (`Billeasy_<username>.db`). |
| **Dashboard (`MainActivity`)** | Real-time store overview showing today's revenue, total products, low-stock alerts, and quick-action navigation cards for Inventory, New Bill, Bills, and Profile. |
| **Inventory Management** | Full CRUD for products (name, category, price, quantity, supplier), live search filtering, stock status views (*All Products*, *Low Stock*, *Out of Stock*), and low-stock threshold alerts. |
| **Camera Integration** | Hardware camera capture (`android.permission.CAMERA`) via `FileProvider` to photograph physical products, compress bitmaps, store local image URIs, and bind them to product records. |
| **Interactive POS Billing Engine** | Real-time cart builder with dynamic quantity adjustments, overselling protection against available stock, custom discounts, automated GST calculation, and instant invoice generation. |
| **Atomic Stock Deduction** | Wraps bill header insertion, line-item persistence, and product stock decrement inside a single atomic SQLite transaction to guarantee data integrity. |
| **Transactions & Audit History** | Chronological history of all past invoices with search, itemized bill receipt views (`BillDetailsActivity`), receipt/PDF generation, and deletion controls. |
| **Sales Analytics** | Dynamic date filters (*All Time*, *Today*, *This Week*, *Pick Date*, *Date Range*) displaying total sales, products sold, total bills, average bill value, top-selling product, total discounts, and GST collected. |
| **Store Profile & Branding** | Manage store name, proprietor/owner name, contact phone, physical address, and **GSTIN** for customized invoicing, plus store location via Google Maps (`geo:` intent). |

---

## System Architecture

BillEasy follows a clean **4-layer architecture** that separates UI rendering, business logic, data access, and tenant-isolated storage:

<div align="center">
  <img src="docs/images/architecture.jpg" alt="BillEasy Multi-Tenant Layered System Architecture" width="100%" />
</div>

- **Presentation Layer (UI):** XML Material Design layouts, feature-scoped `Activity` classes, and custom `RecyclerView` adapters (`ProductAdapter`, `CartAdapter`, `BillAdapter`, `BillItemAdapter`, `SelectProductAdapter`, `ProductBillingAdapter`, `TransactionAdapter`).
- **Business Logic Layer:** Domain models (`Product`, `Bill`, `BillItem`, `CartItem`, `Transaction`), input validation, reactive invoicing & GST calculation engine, and sales analytics processor.
- **Data Access Layer:** `DatabaseHelper` (extending `SQLiteOpenHelper`) for dynamic DB resolution, CRUD, atomic transactions, and aggregations, plus `SessionManager` wrapping `SharedPreferences`.
- **Data Persistence Layer:** Isolated per-user SQLite databases (`Billeasy_<username>.db`) alongside persistent session state (`isLoggedIn`, active username).
- **Hardware Abstraction:** Android Camera subsystem accessed via explicit `android.permission.CAMERA` permission and `androidx.core.content.FileProvider`.

---

## Authentication & Multi-Tenancy

Every merchant account operates inside a dedicated, physically separated SQLite database file created dynamically upon registration.

<div align="center">
  <img src="docs/images/auth-multitenancy.jpg" alt="BillEasy Authentication and Dynamic Multi-Tenancy Workflow" width="100%" />
</div>

### How It Works
1. **App Launch (`LoginActivity`):** Checks `SharedPreferences` via `SessionManager`.
   - If `isLoggedIn = true`: reads the active username, mounts `Billeasy_<username>.db`, and navigates directly to `MainActivity`.
   - If `isLoggedIn = false`: displays the login screen.
2. **Registration (`RegisterActivity`):** Validates Store Name, Username, Phone Number, and Password; checks uniqueness in the central authentication registry; provisions a fresh `Billeasy_<username>.db` containing the `Products`, `Bills`, `BillItems`, and `StoreProfile` tables.
3. **Login:** Verifies credentials against the registry, sets `isLoggedIn = true`, persists the active username, mounts the tenant database, and opens the dashboard.

---

## POS Billing Engine

The interactive checkout workflow in `NewBillActivity` calculates totals in real time and commits invoices atomically to prevent stock discrepancies.

<div align="center">
  <img src="docs/images/billing-workflow.jpg" alt="BillEasy POS Billing and Atomic Stock Deduction Flow" width="100%" />
</div>

### Calculation Formula

$$\text{Subtotal} = \sum (\text{price}_i \times \text{quantity}_i)$$

$$\text{DiscountAmount} = \text{Subtotal} \times \left(\frac{\text{DiscountPercentage}}{100}\right)$$

$$\text{TaxableAmount} = \text{Subtotal} - \text{DiscountAmount}$$

$$\text{GSTAmount} = \text{TaxableAmount} \times \left(\frac{\text{GSTRate}}{100}\right)$$

$$\text{FinalTotal} = \text{TaxableAmount} + \text{GSTAmount}$$

### Atomic Checkout Transaction
When the merchant taps **Save / Generate Bill**, `DatabaseHelper` executes the following inside a single SQLite transaction:
1. Inserts a new invoice row into `Bills` (`customer_name`, `subtotal`, `discount`, `gst`, `total`, `date`).
2. Retrieves the generated `bill_id`.
3. For each `CartItem`:
   - Inserts a snapshot row into `BillItems` (`bill_id`, `product_id`, `product_name`, `price`, `quantity`, `total`).
   - Decrements inventory: `UPDATE Products SET quantity = quantity - item.quantity WHERE id = item.product_id`.
4. Commits the transaction, clears the active cart, and routes to `BillDetailsActivity`.

---

## Database Schema

Each tenant database (`Billeasy_<username>.db`) stores four relational tables:

```mermaid
erDiagram
    PRODUCTS {
        INTEGER id PK
        TEXT name
        TEXT category
        REAL price
        INTEGER quantity
        TEXT supplier
        TEXT image_path
    }
    BILLS {
        INTEGER id PK
        TEXT customer_name
        REAL subtotal
        REAL discount
        REAL gst
        REAL total
        TEXT date
    }
    BILL_ITEMS {
        INTEGER id PK
        INTEGER bill_id FK
        INTEGER product_id FK
        TEXT product_name
        REAL price
        INTEGER quantity
        REAL total
    }
    STORE_PROFILE {
        INTEGER id PK
        TEXT store_name
        TEXT owner_name
        TEXT phone
        TEXT address
        TEXT gst_number
    }

    BILLS ||--o{ BILL_ITEMS : "contains"
    PRODUCTS ||--o{ BILL_ITEMS : "referenced by"
```

<details>
<summary><b>View Detailed Table Definitions</b></summary>

#### `Products`
| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | `INTEGER` | Primary Key, Auto Increment, unique product identifier |
| `name` | `TEXT` | Name of the product (`NOT NULL`) |
| `category` | `TEXT` | Product classification category |
| `price` | `REAL` | Selling unit price (`NOT NULL`) |
| `quantity` | `INTEGER` | Available in-stock inventory count (`NOT NULL`) |
| `supplier` | `TEXT` | Supplier / distributor name |
| `image_path` | `TEXT` | Local file system URI of the captured product photo |

#### `Bills`
| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | `INTEGER` | Primary Key, Auto Increment, unique invoice identifier |
| `customer_name` | `TEXT` | Customer name associated with the invoice |
| `subtotal` | `REAL` | Total bill amount before deductions |
| `discount` | `REAL` | Applied discount amount |
| `gst` | `REAL` | Applied Goods and Services Tax (GST) value |
| `total` | `REAL` | Final payable bill amount |
| `date` | `TEXT` | Date and timestamp of transaction generation |

#### `BillItems`
| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | `INTEGER` | Primary Key, Auto Increment, line item identifier |
| `bill_id` | `INTEGER` | Foreign key linking to `Bills(id)` |
| `product_id` | `INTEGER` | Reference ID linking to `Products(id)` |
| `product_name` | `TEXT` | Snapshot product name at time of sale |
| `price` | `REAL` | Unit selling price at time of sale |
| `quantity` | `INTEGER` | Number of units purchased |
| `total` | `REAL` | Calculated line item total (`price * quantity`) |

#### `StoreProfile`
| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | `INTEGER` | Primary Key, singleton store profile identifier |
| `store_name` | `TEXT` | Commercial store name printed on invoices |
| `owner_name` | `TEXT` | Proprietor / store owner name |
| `phone` | `TEXT` | Store contact phone number |
| `address` | `TEXT` | Physical commercial store address |
| `gst_number` | `TEXT` | Registered GSTIN tax identification number |

</details>

---

## Project Structure

Package root: `com.exp1.billeasy`

```text
BillEasy/
├── app/
│   ├── build.gradle.kts                  # App-level Gradle config (SDK 24–34, Java 11)
│   └── src/main/
│       ├── AndroidManifest.xml           # Permissions, FileProvider & Activity declarations
│       ├── java/com/exp1/billeasy/
│       │   ├── MainActivity.java         # Dashboard & quick-action navigation
│       │   ├── auth/
│       │   │   ├── LoginActivity.java    # Launcher activity & session check
│       │   │   ├── RegisterActivity.java # Account creation & DB provisioning
│       │   │   └── ProfileActivity.java  # Store branding, GSTIN & Maps intent
│       │   ├── inventory/
│       │   │   ├── InventoryActivity.java
│       │   │   ├── AddProductActivity.java
│       │   │   ├── EditProductActivity.java
│       │   │   └── ProductDetailsActivity.java
│       │   ├── billing/
│       │   │   ├── NewBillActivity.java      # POS cart, discount & GST engine
│       │   │   └── BillDetailsActivity.java  # Itemized receipt & PDF view
│       │   ├── analytics/
│       │   │   ├── AnalyticsActivity.java    # Date-filtered sales metrics
│       │   │   └── TransactionsActivity.java # Invoice audit history
│       │   ├── adapters/
│       │   │   ├── BillAdapter.java
│       │   │   ├── BillItemAdapter.java
│       │   │   ├── CartAdapter.java
│       │   │   ├── ProductAdapter.java
│       │   │   ├── ProductBillingAdapter.java
│       │   │   ├── SelectProductAdapter.java
│       │   │   └── TransactionAdapter.java
│       │   ├── models/
│       │   │   ├── Bill.java
│       │   │   ├── BillItem.java
│       │   │   ├── CartItem.java
│       │   │   ├── Product.java
│       │   │   └── Transaction.java
│       │   └── database/
│       │       └── DatabaseHelper.java       # Multi-tenant SQLiteOpenHelper
│       └── res/                              # XML layouts, drawables, mipmaps, themes
├── docs/images/                              # README banner & architecture infographics
├── gradle/                                   # Version catalog & Gradle wrapper
├── build.gradle.kts
└── settings.gradle.kts
```

---

## Tech Stack & Requirements

- **Language:** Java 11
- **UI & Design:** XML Layouts, Google Material Components, AndroidX (`AppCompat`, `ConstraintLayout`, `RecyclerView`, `CardView`, `Core KTX`)
- **Local Persistence:** SQLite via `SQLiteOpenHelper` + `SharedPreferences`
- **Build System:** Gradle with Kotlin DSL (`build.gradle.kts`)
- **SDK Compatibility:**
  - `minSdk`: **24** (Android 7.0 Nougat)
  - `targetSdk` / `compileSdk`: **34** (Android 14)
- **Permissions & Providers:**
  - `android.permission.CAMERA` (product photo capture)
  - `androidx.core.content.FileProvider` (`com.exp1.billeasy.fileprovider`)
  - `<queries>` for Google Maps (`geo:` intent)

---

## Getting Started

### Prerequisites
- **Android Studio** (Giraffe / Hedgehog / Jellyfish or newer)
- **JDK 11** or higher
- **Android SDK 34** installed via SDK Manager
- Physical Android device (recommended for camera testing) or Android Emulator (API 24+)

### Installation & Running

1. **Clone the repository:**
   ```bash
   git clone https://github.com/MissionAdak/BillEasy.git
   cd BillEasy
   ```

2. **Open in Android Studio:**
   - Select **File → Open...** and choose the cloned `BillEasy` folder.
   - Allow Gradle to sync dependencies automatically.

3. **Build & Run:**
   - Connect an Android device or launch an emulator.
   - Click **Run (`Shift + F10`)** to install and launch `BillEasy` (`LoginActivity`).

4. **Command-line build (optional):**
   ```bash
   ./gradlew assembleDebug
   ```

---

## Verification & Testing Scenarios

The application has been verified against the following core workflows:
- ✅ Valid registration & login flow
- ✅ Duplicate username registration prevention
- ✅ Dynamic SQLite database provisioning and strict data isolation between accounts
- ✅ Hardware camera photo capture and image URI persistence
- ✅ Cart stock validation preventing overselling beyond available inventory
- ✅ Real-time arithmetic accuracy for Subtotal, Discount, GST, and Final Total
- ✅ Persistent inventory stock reduction after atomic bill checkout
- ✅ App restart with persisted `SharedPreferences` session

---

## Roadmap

Future enhancements planned for BillEasy:
- [ ] **Bluetooth Thermal Printer Integration** for instant physical receipt printing
- [ ] **UPI QR Code Payments** embedded directly on checkout screens and invoices
- [ ] **Cloud Synchronization & Backup** for multi-device store access
- [ ] **Barcode / QR Scanner** for rapid product lookup and checkout

---

<div align="center">

Built for small & medium retail businesses — **fast, reliable, and offline-first**.

[MissionAdak/BillEasy](https://github.com/MissionAdak/BillEasy)

</div>
