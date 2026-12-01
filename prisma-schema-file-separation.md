# Prisma Schema File Separation

This project follows a modular Prisma schema structure to keep database models, enums, and configurations organized and maintainable.

Instead of keeping everything in a single `schema.prisma` file, Prisma schema definitions are separated into multiple files.

## 1. Project Structure

```text
prisma/
├── schema.prisma
│
├── models/
│   ├── user.prisma
│   ├── campus.prisma
│   └── category.prisma
│
├── enums/
│   └── common.prisma
│
└── migrations/
```

## 2. schema.prisma

**File:** `prisma/schema.prisma`

**Responsibilities:**
- Define the Prisma Client generator.
- Configure the database provider.
- Keep the main Prisma schema configuration.
- Serve as the entry point for the separated schema files.

```prisma
generator client {
  provider = "prisma-client"
  output   = "../src/generated/prisma"
}

datasource db {
  provider = "postgresql"
}
```

## 3. Model Files

Each database model is maintained in a separate file inside the `models/` directory.

### 3.1 user.prisma

**File:** `prisma/models/user.prisma`

**Responsibilities:**
- Define the User model.
- Declare user-related fields.
- Define relationships with other models.

```prisma
model User {
  id        String   @id @default(uuid(7))
  name      String
  email     String   @unique
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@map("users")
}
```

### 3.2 campus.prisma

**File:** `prisma/models/campus.prisma`

**Responsibilities:**
- Define the Campus model.
- Store campus-related information.
- Define relationships with other models.

```prisma
model Campus {
  id        String   @id @default(uuid(7))
  name      String
  address   String
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@map("campuses")
}
```

### 3.3 category.prisma

**File:** `prisma/models/category.prisma`

**Responsibilities:**
- Define the Category model.
- Store category-related information.
- Define relationships with other models.

```prisma
model Category {
  id        String   @id @default(uuid(7))
  name      String   @unique
  createdAt DateTime @default(now())

  @@map("categories")
}
```

## 4. Enum Files

Keep related enums in separate files inside the `enums/` directory.

**File:** `prisma/enums/common.prisma`

**Responsibilities:**
- Centralize enum definitions.
- Keep model-specific status and role values organized.
- Avoid unnecessary duplication of enum definitions.

```prisma
enum UserRole {
  STUDENT
  ADMIN
}

enum Status {
  ACTIVE
  INACTIVE
}
```

## 5. Benefits

- Better schema organization.
- Improved readability and maintainability.
- Easier management of large database schemas.
- Separate model and enum definitions.
- Easier collaboration when multiple developers work on the project.
- Supports scalable database architecture.

## 6. Important Notes

- Keep `schema.prisma` as the main schema configuration file.
- Use separate files for individual models.
- Organize related enums in the `enums/` directory.
- Maintain model relationships across different schema files.
- Prisma supports multiple `.prisma` files through multi-file schema configuration.
- Keep all schema files inside the configured Prisma schema directory.
- Run Prisma formatting and validation after making schema changes.

**Commands:**

```bash
# Format Prisma Schema
bunx prisma format

# Validate Prisma Schema
bunx prisma validate

# Create and apply migration
bunx prisma migrate dev --name init

# Generate Prisma Client
bunx prisma generate
```