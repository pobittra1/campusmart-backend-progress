# Prisma 7 Setup with PostgreSQL & Bun

A step-by-step guide to configuring Prisma 7 with PostgreSQL, TypeScript, and Bun.

## 1. Install Dependencies

Install Prisma CLI and PostgreSQL types as development dependencies:

```bash
bun add prisma@prev @types/pg --dev
```

Install Prisma Client, PostgreSQL adapter, PostgreSQL driver, and dotenv:

```bash
bun add @prisma/client@7 @prisma/adapter-pg pg dotenv
```

## 2. Configure TypeScript

Update the following options in `tsconfig.json`:

```json
{
  "compilerOptions": {
    "module": "ESNext",
    "moduleResolution": "bundler",
    "target": "ES2023",
    "strict": true,
    "esModuleInterop": true,
    "ignoreDeprecations": "6.0"
  }
}
```

## 3. Configure ES Modules

Add the following property to `package.json`:

```json
{
  "type": "module"
}
```

## 4. Initialize Prisma

Check the Prisma CLI:

```bash
bunx prisma
```

Initialize Prisma with PostgreSQL as the datasource:

```bash
bunx --bun prisma init --datasource-provider postgresql --output ../generated/prisma
```

This creates the initial Prisma configuration files, including:

- `prisma/schema.prisma`
- `prisma7.config.ts`
- `.env`

## 5. Configure Database Connection

Update the `DATABASE_URL` inside the `.env` file with your PostgreSQL credentials:

```env
DATABASE_URL="postgresql://username:password@localhost:5432/database_name?schema=public"
```

Replace:
- `username` with your PostgreSQL username.
- `password` with your PostgreSQL password.
- `database_name` with your database name.

## 6. Create a Test Model

Add a `Campus` model to `prisma/schema.prisma`:

```prisma
model Campus {
  id        String   @id @default(uuid(7))
  name      String   @db.VarChar(150)
  code      String   @unique @db.VarChar(20)
  address   String   @db.Text
  isActive  Boolean  @default(true)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@index([code], name: "idx_campus_code")
  @@map("campuses")
}
```

## 7. Configure Environment Variables

Import dotenv configuration inside `prisma7.config.ts`:

```typescript
import "dotenv/config";
```

This loads environment variables from the `.env` file.

## 8. Run Database Migration

Create and apply the initial database migration:

```bash
bunx prisma migrate dev --name init
```

This creates the database table based on your Prisma schema.

## 9. Configure Prisma Client Output

Update the generator output path in `prisma/schema.prisma`:

```prisma
generator client {
  provider = "prisma-client"
  output   = "../src/generated/prisma"
}
```

## 10. Generate Prisma Client

Generate the Prisma Client:

```bash
bunx prisma generate
```

## 11. Test Database Connection with an API

Add a basic test route to `app.ts`:

```typescript
// Basic route
app.get("/", async (req: Request, res: Response) => {
  const campus = await prisma.campus.create({
    data: {
      name: "dhaka university",
      code: "DU",
      address: "Dhaka Central",
    },
  });

  res.status(201).json({
    success: true,
    message: "Api is Working !",
    data: campus,
  });
});
```

Make sure your Prisma Client is properly initialized using the PostgreSQL adapter and imported into `app.ts`.

## 12. Start the Server

Run your development server:

```bash
bun run dev
```

## 13. Test with Postman

Open Postman and send a request:

- Method: `GET`
- URL: `http://localhost:PORT/`

If everything is configured correctly, the API will create a new Campus record in PostgreSQL and return the created data.

Expected response structure:

```json
{
  "success": true,
  "message": "Api is Working !",
  "data": {
    "id": "generated-uuid",
    "name": "dhaka university",
    "code": "DU",
    "address": "Dhaka Central",
    "isActive": true,
    "createdAt": "timestamp",
    "updatedAt": "timestamp"
  }
}
```

## Setup Completed

Prisma 7 is now configured with PostgreSQL, Bun, and TypeScript.

You have successfully:
- Installed Prisma 7 and PostgreSQL dependencies.
- Configured TypeScript and ES Modules.
- Initialized Prisma with PostgreSQL.
- Connected Prisma to the database.
- Created and migrated a test model.
- Generated Prisma Client.
- Tested database operations through an API.