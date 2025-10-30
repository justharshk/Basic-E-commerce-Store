# E-Commerce Database ER Diagram

## Mermaid Diagram

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    USER ||--o{ REVIEW : writes
    USER }o--o{ PRODUCT : "wishlist (many-to-many)"
    PRODUCT ||--o{ REVIEW : contains
    PRODUCT ||--o{ ORDER_ITEM : referenced_in
    ORDER ||--|{ ORDER_ITEM : contains
    
    USER {
        ObjectId _id PK
        String name
        String email UK
        String password
        String googleId UK
        String role "enum: user, admin"
        String avatar
        Object address "embedded"
        String phone
        String nationality
        String currency
        ObjectId[] wishlist "ref: Product"
        ObjectId[] orderHistory "ref: Order"
        Boolean isEmailVerified
        String emailVerificationToken
        String passwordResetToken
        Date passwordResetExpires
        Date createdAt
        Date updatedAt
    }
    
    PRODUCT {
        ObjectId _id PK
        String name
        String description
        Number price
        Number originalPrice
        Object[] images "embedded"
        String category "enum"
        String subcategory
        String brand
        Number stock
        Number sold
        Number ratings
        Number numOfReviews
        Object[] reviews "embedded"
        String[] features
        Map specifications
        Number weight
        Object dimensions "embedded"
        Boolean isActive
        Boolean isFeatured
        String[] tags
        String seoTitle
        String seoDescription
        Date createdAt
        Date updatedAt
    }
    
    ORDER {
        ObjectId _id PK
        ObjectId user FK "ref: User"
        Object[] orderItems "embedded"
        Object shippingAddress "embedded"
        String paymentMethod "enum"
        Object paymentResult "embedded"
        Number itemsPrice
        Number taxPrice
        Number shippingPrice
        Number totalPrice
        Boolean isPaid
        Date paidAt
        Boolean isDelivered
        Date deliveredAt
        String status "enum: pending, processing, shipped, delivered, cancelled"
        String trackingNumber
        String notes
        Date createdAt
        Date updatedAt
    }
    
    REVIEW {
        ObjectId _id PK
        ObjectId user FK "ref: User"
        String name
        Number rating "1-5"
        String comment
        Number helpful
        Date createdAt
        Date updatedAt
    }
    
    ORDER_ITEM {
        ObjectId product FK "ref: Product"
        String name
        String image
        Number price
        Number quantity
    }
    
    SHIPPING_ADDRESS {
        String name
        String street
        String city
        String state
        String zipCode
        String country
        String phone
    }
    
    PRODUCT_IMAGE {
        String public_id
        String url
    }
    
    ADDRESS {
        String street
        String city
        String state
        String zipCode
        String country
    }
```

## Entity Details

### 1. USER Entity
**Primary Entity representing system users**

| Attribute | Type | Description | Constraints |
|-----------|------|-------------|-------------|
| _id | ObjectId | Primary Key | Auto-generated |
| name | String | User's full name | Required, max 50 chars |
| email | String | User's email | Required, unique, validated |
| password | String | Hashed password | Required, min 6 chars |
| googleId | String | Google OAuth ID | Unique, sparse index |
| role | String | User role | Enum: user/admin, default: user |
| avatar | String | Profile picture URL | Optional |
| address | Object | User's address | Embedded object |
| phone | String | Contact number | Optional |
| nationality | String | User's nationality | Default: India |
| currency | String | Preferred currency | Default: INR |
| wishlist | ObjectId[] | Product wishlist | References Product |
| orderHistory | ObjectId[] | Past orders | References Order |
| isEmailVerified | Boolean | Email verification status | Default: false |
| timestamps | Date | Created/Updated timestamps | Auto-generated |

**Relationships:**
- 1:N with ORDER (One user can have many orders)
- M:N with PRODUCT (Wishlist - many users can wishlist many products)
- 1:N with REVIEW (One user can write many reviews)

---

### 2. PRODUCT Entity
**Represents items available for purchase**

| Attribute | Type | Description | Constraints |
|-----------|------|-------------|-------------|
| _id | ObjectId | Primary Key | Auto-generated |
| name | String | Product name | Required, max 100 chars |
| description | String | Product details | Required, max 2000 chars |
| price | Number | Current price | Required, min: 0 |
| originalPrice | Number | Original price (for discounts) | Optional |
| images | Object[] | Product images | Array of {public_id, url} |
| category | String | Main category | Enum: Electronics, Clothing, etc. |
| subcategory | String | Sub-category | Optional |
| brand | String | Brand name | Optional |
| stock | Number | Available quantity | Required, min: 0 |
| sold | Number | Units sold | Default: 0 |
| ratings | Number | Average rating | Calculated from reviews |
| numOfReviews | Number | Review count | Calculated from reviews |
| reviews | Object[] | Product reviews | Embedded REVIEW objects |
| features | String[] | Key features | Array of strings |
| specifications | Map | Product specs | Key-value pairs |
| weight | Number | Product weight | Optional |
| dimensions | Object | Product dimensions | {length, width, height} |
| isActive | Boolean | Active status | Default: true |
| isFeatured | Boolean | Featured product | Default: false |
| tags | String[] | Search tags | Array of strings |
| seoTitle | String | SEO title | Optional |
| seoDescription | String | SEO description | Optional |
| timestamps | Date | Created/Updated timestamps | Auto-generated |

**Relationships:**
- M:N with USER (Via wishlist)
- 1:N with REVIEW (Embedded - one product has many reviews)
- 1:N with ORDER_ITEM (One product can be in many order items)

**Indexes:**
- Text index on: name, description, category, brand (for search)

---

### 3. ORDER Entity
**Represents customer orders**

| Attribute | Type | Description | Constraints |
|-----------|------|-------------|-------------|
| _id | ObjectId | Primary Key | Auto-generated |
| user | ObjectId | Customer reference | Required, ref: User |
| orderItems | Object[] | Ordered products | Embedded ORDER_ITEM objects |
| shippingAddress | Object | Delivery address | Embedded SHIPPING_ADDRESS |
| paymentMethod | String | Payment method | Enum: credit_card, debit_card, paypal, cod |
| paymentResult | Object | Payment details | {id, status, update_time, email} |
| itemsPrice | Number | Subtotal | Required, default: 0 |
| taxPrice | Number | Tax amount | Required, default: 0 |
| shippingPrice | Number | Shipping cost | Required, default: 0 |
| totalPrice | Number | Total amount | Calculated on save |
| isPaid | Boolean | Payment status | Default: false |
| paidAt | Date | Payment timestamp | Optional |
| isDelivered | Boolean | Delivery status | Default: false |
| deliveredAt | Date | Delivery timestamp | Optional |
| status | String | Order status | Enum: pending, processing, shipped, delivered, cancelled |
| trackingNumber | String | Shipment tracking | Optional |
| notes | String | Order notes | Optional |
| timestamps | Date | Created/Updated timestamps | Auto-generated |

**Relationships:**
- N:1 with USER (Many orders belong to one user)
- 1:N with ORDER_ITEM (Embedded - one order has many items)

**Hooks:**
- Pre-save: Calculates totalPrice from itemsPrice + taxPrice + shippingPrice

---

### 4. REVIEW Entity (Embedded in Product)
**Product reviews by users**

| Attribute | Type | Description | Constraints |
|-----------|------|-------------|-------------|
| _id | ObjectId | Primary Key | Auto-generated |
| user | ObjectId | Reviewer reference | Required, ref: User |
| name | String | Reviewer name | Required |
| rating | Number | Star rating | Required, 1-5 |
| comment | String | Review text | Required |
| helpful | Number | Helpful votes | Default: 0 |
| timestamps | Date | Created/Updated timestamps | Auto-generated |

**Relationships:**
- N:1 with USER (Many reviews by one user)
- N:1 with PRODUCT (Embedded - many reviews for one product)

**Note:** This is an embedded subdocument within Product

---

### 5. ORDER_ITEM Entity (Embedded in Order)
**Individual items within an order**

| Attribute | Type | Description | Constraints |
|-----------|------|-------------|-------------|
| product | ObjectId | Product reference | Required, ref: Product |
| name | String | Product name snapshot | Required |
| image | String | Product image snapshot | Required |
| price | Number | Price at purchase | Required |
| quantity | Number | Quantity ordered | Required, min: 1 |

**Relationships:**
- N:1 with PRODUCT (References the product)
- N:1 with ORDER (Embedded within order)

**Note:** This is an embedded subdocument within Order. Stores snapshot of product data at time of purchase.

---

### 6. SHIPPING_ADDRESS Entity (Embedded in Order)
**Delivery address for an order**

| Attribute | Type | Description | Constraints |
|-----------|------|-------------|-------------|
| name | String | Recipient name | Required |
| street | String | Street address | Required |
| city | String | City | Required |
| state | String | State/Province | Required |
| zipCode | String | Postal code | Required |
| country | String | Country | Required |
| phone | String | Contact number | Required |

**Note:** This is an embedded subdocument within Order

---

### 7. Supporting Embedded Objects

#### PRODUCT_IMAGE (Embedded in Product.images[])
- `public_id`: String (Cloudinary ID)
- `url`: String (Image URL)

#### ADDRESS (Embedded in User.address)
- `street`: String
- `city`: String
- `state`: String
- `zipCode`: String
- `country`: String

#### DIMENSIONS (Embedded in Product.dimensions)
- `length`: Number
- `width`: Number
- `height`: Number

---

## Relationships Summary

```
USER (1) ----< (N) ORDER
  - One user can place multiple orders
  - Foreign key: ORDER.user → USER._id

USER (N) >----< (N) PRODUCT (via wishlist)
  - Many-to-many relationship through USER.wishlist array
  - Array of ObjectIds: USER.wishlist → PRODUCT._id

PRODUCT (1) ----< (N) REVIEW (embedded)
  - One product can have multiple reviews
  - Reviews are embedded in PRODUCT.reviews array

USER (1) ----< (N) REVIEW
  - One user can write multiple reviews
  - Foreign key: REVIEW.user → USER._id

ORDER (1) ----< (N) ORDER_ITEM (embedded)
  - One order contains multiple order items
  - Order items are embedded in ORDER.orderItems array

PRODUCT (1) ----< (N) ORDER_ITEM
  - One product can appear in multiple order items
  - Foreign key: ORDER_ITEM.product → PRODUCT._id
```

---

## Database Indexes

### USER Collection
- **Unique Index**: `email`
- **Sparse Unique Index**: `googleId` (sparse allows multiple null values)

### PRODUCT Collection
- **Text Index**: `name`, `description`, `category`, `brand` (for full-text search)
- **Compound Index**: `category`, `isActive` (for filtering active products by category)

### ORDER Collection
- **Index**: `user` (for quick user order lookup)
- **Compound Index**: `user`, `status` (for filtering user orders by status)

---

## Key Features

### 🔐 Authentication
- Password hashing using bcryptjs (10 salt rounds)
- Support for Google OAuth (via googleId)
- JWT token-based authentication
- Email verification system
- Password reset functionality

### 💰 Multi-Currency Support
- User nationality determines default currency
- Real-time price conversion (8 currencies supported)
- Exchange rates: USD, INR, GBP, EUR, AUD, CAD, JPY, CNY

### 📦 Order Management
- Order lifecycle: pending → processing → shipped → delivered
- Order cancellation support
- Payment tracking (isPaid, paidAt)
- Delivery tracking (trackingNumber)
- Multiple payment methods

### ⭐ Rating & Review System
- Users can review products
- Automatic rating calculation
- Helpful vote counting
- Review timestamps

### 🔍 Product Features
- Full-text search capability
- Category-based organization (10 main categories)
- Subcategory and brand filtering
- Stock management
- Featured products
- SEO optimization fields
- Image gallery (multiple images per product)

---

## Data Flow Examples

### User Registration Flow
```
1. User submits: name, email, password, nationality
2. System maps nationality → currency (India → INR)
3. Password is hashed via pre-save hook
4. User document created with default role: 'user'
5. Email verification token generated
```

### Order Creation Flow
```
1. User adds products to cart (frontend state)
2. User proceeds to checkout
3. System creates orderItems[] with product snapshots
4. System calculates: itemsPrice, taxPrice, shippingPrice
5. Pre-save hook calculates: totalPrice
6. Order created with status: 'pending'
7. Order._id added to User.orderHistory
8. Product.stock decremented
9. Product.sold incremented
```

### Product Review Flow
```
1. User submits review (rating, comment)
2. Review subdocument created in Product.reviews[]
3. Product.calculateAverageRating() method called
4. Product.ratings and Product.numOfReviews updated
```

---

## MongoDB Schema Design Decisions

### ✅ Embedded Documents Used For:
1. **Reviews in Products**: Reviews are always accessed with products
2. **Order Items in Orders**: Order items are never queried independently
3. **Shipping Address in Orders**: Address is specific to each order
4. **Product Images**: Images are always displayed with products
5. **User Address**: Address is part of user profile

### ✅ References Used For:
1. **User ↔ Orders**: Users and orders are queried independently
2. **Product ↔ Order Items**: Products exist independently of orders
3. **User ↔ Reviews**: Users and reviews need bi-directional queries
4. **User ↔ Wishlist**: Many-to-many relationship requires references

### 📊 Performance Optimizations:
- **Data Duplication**: Order items store product name/image/price snapshots (prevents changes to product affecting historical orders)
- **Calculated Fields**: `ratings`, `numOfReviews` stored rather than calculated on each query
- **Indexes**: Text search, category filtering, user order lookup
- **Embedded Documents**: Reduce joins for frequently accessed related data

---

## Cardinality Summary

| Relationship | Type | Example |
|-------------|------|---------|
| User → Orders | 1:N | One user can have 0 to many orders |
| User ↔ Products (Wishlist) | M:N | Many users can wishlist many products |
| Product → Reviews | 1:N | One product can have 0 to many reviews |
| User → Reviews | 1:N | One user can write 0 to many reviews |
| Order → Order Items | 1:N | One order contains 1 to many items |
| Product → Order Items | 1:N | One product can be in 0 to many orders |

---

## Sample Document Examples

### User Document
```json
{
  "_id": "6900...",
  "name": "John Doe",
  "email": "john@example.com",
  "password": "$2a$10$hashed...",
  "role": "user",
  "nationality": "United States",
  "currency": "USD",
  "wishlist": ["product_id_1", "product_id_2"],
  "orderHistory": ["order_id_1", "order_id_2"],
  "address": {
    "street": "123 Main St",
    "city": "New York",
    "state": "NY",
    "zipCode": "10001",
    "country": "USA"
  },
  "createdAt": "2025-01-15T10:00:00.000Z",
  "updatedAt": "2025-01-20T15:30:00.000Z"
}
```

### Product Document
```json
{
  "_id": "prod123...",
  "name": "iPhone 15 Pro",
  "description": "Latest iPhone with A17 chip",
  "price": 999,
  "originalPrice": 1099,
  "category": "Electronics",
  "subcategory": "Smartphones",
  "brand": "Apple",
  "stock": 50,
  "sold": 150,
  "ratings": 4.5,
  "numOfReviews": 23,
  "images": [
    {"public_id": "img123", "url": "https://..."}
  ],
  "reviews": [
    {
      "user": "user_id_1",
      "name": "Jane Smith",
      "rating": 5,
      "comment": "Excellent product!",
      "helpful": 12,
      "createdAt": "2025-01-18T09:00:00.000Z"
    }
  ],
  "features": ["A17 Pro chip", "48MP camera", "Titanium design"],
  "isFeatured": true,
  "isActive": true,
  "createdAt": "2025-01-01T00:00:00.000Z",
  "updatedAt": "2025-01-20T12:00:00.000Z"
}
```

### Order Document
```json
{
  "_id": "order456...",
  "user": "user_id_1",
  "orderItems": [
    {
      "product": "prod123",
      "name": "iPhone 15 Pro",
      "image": "https://...",
      "price": 999,
      "quantity": 1
    }
  ],
  "shippingAddress": {
    "name": "John Doe",
    "street": "123 Main St",
    "city": "New York",
    "state": "NY",
    "zipCode": "10001",
    "country": "USA",
    "phone": "+1-555-0123"
  },
  "paymentMethod": "credit_card",
  "itemsPrice": 999,
  "taxPrice": 79.92,
  "shippingPrice": 0,
  "totalPrice": 1078.92,
  "isPaid": true,
  "paidAt": "2025-01-20T14:00:00.000Z",
  "status": "processing",
  "createdAt": "2025-01-20T13:45:00.000Z",
  "updatedAt": "2025-01-20T14:00:00.000Z"
}
```

---

## Notes
- All timestamps are automatically managed by Mongoose (`timestamps: true`)
- MongoDB's `_id` is used as the primary key for all collections
- Foreign keys use MongoDB's `ObjectId` type with `ref` option for population
- Embedded documents don't have separate collections
- Pre-save hooks handle password hashing and total price calculation
- Text indexes enable full-text search on products

