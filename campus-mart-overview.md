# CampusMart

### A Campus-Based Student Marketplace

## 1. Project Overview

CampusMart is a campus-based online marketplace where students can buy and sell their used or new products within their own campus.

Students can create accounts, apply to become sellers, publish product listings, manage their own posts, and explore products listed by other students.

The main goal is to create a simple, secure, and organized marketplace exclusively for a campus community.

## 2. Project Objectives

- Create a digital marketplace for campus students.
- Allow students to buy and sell products within their campus.
- Provide a secure authentication system.
- Allow students to apply for seller access.
- Give approved sellers full control over their own product listings.
- Make product discovery easier through search, filtering, sorting, and pagination.
- Provide an admin panel to manage students, sellers, categories, and products.
- Build a scalable backend structure that can support more features in the future.

## 3. User Roles

### Guest

- Browse available products.
- Search products.
- Filter and sort products.
- View product details.
- View seller information.

### Student

- Register and log in.
- Manage personal profile.
- Browse and search products.
- View product details.
- Add products to wishlist.
- Contact sellers.
- Apply to become a seller.
- Report inappropriate products.

### Approved Seller

An approved seller is also a regular student. There is no separate seller account.

- Create product listings.
- Edit own product listings.
- Delete own product listings.
- View all own product listings.
- View individual product details.
- Update product availability.
- Mark products as sold.
- Manage product images.
- View basic listing statistics.

### Admin

- Manage students.
- Approve or reject seller applications.
- Suspend or reactivate sellers.
- Create, update, and deactivate categories.
- View and manage all product listings.
- Remove inappropriate products.
- Manage product reports.
- Monitor marketplace activities.

## 4. Authentication & Student Management

- Student registration and login.
- Email verification.
- Logout.
- Session management.
- Student profile management.
- Student information management.
- Campus assignment.
- Role-based authorization.
- Account status management.

### User Roles

- STUDENT
- ADMIN

### Seller Status

Seller access will be managed separately from authentication roles.

```ts
enum SellerStatus {
  NOT_REQUESTED
  PENDING
  APPROVED
  REJECTED
  SUSPENDED
}
```

## 5. Seller Management

- Students can apply to become sellers.
- Admin can review seller applications.
- Admin can approve or reject applications.
- Only approved sellers can create product listings.
- Admin can suspend an approved seller.
- Suspended sellers cannot create or manage listings.
- Seller application status will be tracked.

## 6. Product Management

Approved sellers can manage their own products.

### Product Features

- Create a new product listing.
- Update own product information.
- Delete own product listing.
- View all own product listings.
- View product details.
- Upload or provide a product image URL.
- Set product name.
- Add product description.
- Set product price.
- Select product category.
- Select product condition.
- Update product status.
- Mark product as sold.
- View product creation and update dates.

### Product Condition

```ts
enum ProductCondition {
  NEW
  USED
}
```

### Product Status

```ts
enum ProductStatus {
  AVAILABLE
  SOLD
  INACTIVE
  REMOVED
}
```

## 7. Product Discovery

- View all available products.
- Search products by name.
- Search products by description.
- Search products by category.
- Filter products by category.
- Filter products by price range.
- Filter products by condition.
- Filter products by availability.
- Sort products by price.
- Sort products by newest or oldest.
- Pagination.
- View individual product details.

## 8. Category Management

Categories will be stored in a separate database table instead of using an enum.

### Initial Categories

- Electronics
- Books & Stationery
- Clothing
- Accessories
- Sports & Fitness
- Hostel & Room Essentials
- Musical Instruments
- Others

### Category Features

- Admin can create categories.
- Admin can update categories.
- Admin can deactivate categories.
- Students can view available categories.
- Products will be connected to categories through relationships.
- Future support for subcategories using `parentId`.

## 9. Wishlist Management

- Students can add products to their wishlist.
- Students can view their wishlist.
- Students can remove products from their wishlist.
- Prevent duplicate wishlist entries.
- Show product availability in wishlist.

## 10. Seller Dashboard

- View total product listings.
- View available products.
- View sold products.
- View inactive products.
- View all own listings.
- Manage product listings.
- Update product status.

## 11. Admin Management

- View all registered students.
- View student details.
- Manage student accounts.
- View seller applications.
- Approve or reject seller applications.
- Suspend or reactivate sellers.
- Manage categories.
- View all products.
- Remove inappropriate products.
- View reported products.
- Manage product reports.
- Monitor marketplace activities.

## 12. Product Report Management

- Students can report inappropriate products.
- Students can provide a reason for reporting.
- Admin can view reported products.
- Admin can review reports.
- Admin can resolve or reject reports.
- Admin can remove inappropriate product listings.

## 13. Database Models

The initial database structure will include the following models:

1. User
2. Campus
3. Category
4. Product
5. SellerApplication
6. Wishlist
7. ProductReport

### Model Responsibilities

**User**

- Store student and admin information.
- Manage authentication-related user information.
- Store user role and seller status.
- Connect users with their campus.
- Maintain relationships with products, applications, wishlists, and reports.

**Campus**

- Store campus information.
- Manage campus name, code, address, and status.
- Connect students and products to a campus.
- Support multiple campuses in the future.

**Category**

- Store product categories.
- Manage category names and descriptions.
- Support active/inactive status.
- Support future subcategories.

**Product**

- Store product information.
- Connect products with sellers.
- Connect products with categories.
- Connect products with campuses.
- Manage price, condition, image, and status.

**SellerApplication**

- Store seller application information.
- Track application status.
- Store admin review information.
- Maintain seller application history.

**Wishlist**

- Connect students with their favorite products.
- Prevent duplicate wishlist entries.

**ProductReport**

- Store product reports.
- Track report reasons and review status.
- Connect reports with students and products.

## 14. Important Authorization Rules

- Anyone can browse available products.
- Only authenticated students can use protected features.
- Only approved sellers can create products.
- Sellers can update or delete only their own products.
- Sellers cannot modify another seller's products.
- Only admins can manage categories.
- Only admins can approve or reject seller applications.
- Students cannot change their own role or seller status.
- Product seller information must come from the authenticated session.
- A seller can only publish products within their assigned campus.
- Suspended students or sellers cannot perform restricted actions.

## 15. Initial API Modules

### Authentication

- Register
- Login
- Logout
- Get current session

### User

- Get own profile
- Update own profile
- Get student details
- Admin: Get all students
- Admin: Update student status

### Seller

- Apply for seller access
- Get own application
- Admin: Get all applications
- Admin: Approve application
- Admin: Reject application
- Admin: Suspend seller

### Product

- Create product
- Get all products
- Get product by ID
- Update own product
- Delete own product
- Get own products
- Update product status

### Category

- Get all categories
- Get category by ID
- Admin: Create category
- Admin: Update category
- Admin: Delete or deactivate category

### Wishlist

- Add product to wishlist
- Get own wishlist
- Remove product from wishlist

### Product Report

- Report a product
- Get own reports
- Admin: Get all reports
- Admin: Review report
- Admin: Resolve or reject report

## 16. Future Enhancements

The database and backend architecture should be designed so these features can be added later without rebuilding the entire project.

- Multiple product images using a ProductImage model.
- Student-to-student messaging.
- Real-time chat.
- Product reviews and ratings.
- Product view tracking.
- Product recommendations.
- Notifications.
- Order management.
- Cart system.
- Online payment integration.
- Delivery management.
- Product variants.
- Multiple campus support.
- Advanced seller analytics.
- Activity logs.
- Marketplace analytics.

## 17. Suggested Development Roadmap

### Phase 1: Project Setup & Authentication

- Project setup.
- PostgreSQL configuration.
- Prisma configuration.
- Better Auth integration.
- User model setup.
- Student registration and login.
- Role-based authorization.

### Phase 2: Student & Seller Management

- Student profile management.
- Campus assignment.
- Seller application.
- Admin seller approval.
- Seller authorization middleware.

### Phase 3: Category Management

- Category model.
- Category CRUD.
- Category relationships.
- Admin-only category management.

### Phase 4: Product Management

- Product model.
- Create product.
- Get all products.
- Get product by ID.
- Update own product.
- Delete own product.
- Get own products.
- Update product status.

### Phase 5: Product Discovery

- Search.
- Filtering.
- Sorting.
- Pagination.
- Category-based product browsing.

### Phase 6: Student Features

- Wishlist.
- Product reporting.
- Seller information.
- Product availability.

### Phase 7: Admin Management

- Student management.
- Seller management.
- Category management.
- Product moderation.
- Report management.

### Phase 8: Future Enhancements

- Messaging.
- Notifications.
- Reviews.
- Multiple images.
- Orders and payments.
- Multi-campus support.

## 18. Technology Stack

- Runtime: Node.js
- Framework: Express.js
- Language: TypeScript
- Database: PostgreSQL
- ORM: Prisma
- Authentication: Better Auth
- Validation: Zod
- Email: Nodemailer
- API Testing: Postman
- Version Control: Git & GitHub

## 19. Initial Project Scope

The first version of CampusMart will focus on a single campus and its student community.

### Included in Initial Version

- Authentication.
- Student and admin roles.
- Student profile.
- Campus assignment.
- Seller application and approval.
- Category management.
- Product CRUD.
- Own product management.
- Product search and filtering.
- Sorting and pagination.
- Wishlist.
- Basic seller dashboard.
- Product reporting.
- Admin management.

### Not Included Initially

- Shopping cart.
- Online checkout.
- Payment gateway.
- Delivery system.
- Real-time chat.
- Multiple product images.
- Multi-campus user interface.

## 20. Important Database Design Decisions

- A student will use one account for both buying and selling.
- Seller will not be a separate authentication role.
- Seller permissions will depend on `sellerStatus`.
- Category will be a separate database model, not an enum.
- Campus will be a separate model to support future multi-campus expansion.
- Product image will initially be stored as a single optional `String` URL.
- Product images can later be moved into a separate `ProductImage` model.
- Product ownership will be connected through `sellerId`.
- Seller application records will preserve application and review history.
- Existing Better Auth models and fields must be preserved when extending the User model.

---

**Project Name:** CampusMart

**Project Type:** Campus-Based Student Marketplace

**Primary Focus:** Prisma, PostgreSQL, Backend Development, Authentication, Authorization, Database Relationships, CRUD, Search, Filtering, Sorting, and Pagination.
