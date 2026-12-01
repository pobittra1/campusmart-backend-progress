# Modular Architecture (Route → Controller → Service)

This project follows a modular architecture to keep the code clean, organized, maintainable, and scalable.

## 1. Project Structure

```text
src/
├── routes/
│   └── routes.ts
│
├── modules/
│   ├── exampleTable.route.ts
│   ├── exampleTable.controller.ts
│   └── exampleTableService.ts
│
├── app.ts
└── server.ts
```

## 2. routes.ts

**File:** `src/routes/routes.ts`

**Responsibilities:**
- Import all module routes.
- Register module routes centrally.
- Maintain a centralized API route configuration.

```typescript
import { Router } from "express";
import exampleTableRouter from "../modules/exampleTable.route";

const router = Router();

// Module Routes
router.use("/example-tables", exampleTableRouter);

export default router;
```

## 3. app.ts

**File:** `src/app.ts`

**Responsibilities:**
- Initialize the Express application.
- Configure global middlewares.
- Register centralized API routes.
- Configure the root endpoint.

```typescript
import express from "express";
import cors from "cors";
import router from "./routes/routes";

const app = express();

// Global Middlewares
app.use(cors());
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// API Routes
app.use("/api/v1", router);

// Root Route
app.get("/", (req, res) => {
  res.status(200).json({
    success: true,
    message: "API is running!",
  });
});

export default app;
```

## 4. Module Architecture

Each module contains three files:

### 4.1 exampleTable.route.ts

**File:** `src/modules/exampleTable.route.ts`

**Responsibilities:**
- Define API endpoints.
- Configure HTTP methods.
- Connect routes with controller functions.

```typescript
import { Router } from "express";
import * as exampleTableController from "./exampleTable.controller";

const router = Router();

// Create
router.post("/", exampleTableController.create);

// Get All
router.get("/", exampleTableController.getAll);

// Get Single
router.get("/:id", exampleTableController.getSingle);

// Update
router.patch("/:id", exampleTableController.update);

// Delete
router.delete("/:id", exampleTableController.remove);

export default router;
```

### 4.2 exampleTable.controller.ts

**File:** `src/modules/exampleTable.controller.ts`

**Responsibilities:**
- Handle incoming HTTP requests.
- Extract data from `req.body`, `req.params`, and `req.query`.
- Call the appropriate service function.
- Send HTTP responses to the client.

```typescript
import { Request, Response } from "express";
import * as exampleTableService from "./exampleTableService";

// Create
export const create = async (req: Request, res: Response) => {
  try {
    const payload = req.body;
    const result = await exampleTableService.create(payload);

    res.status(201).json({
      success: true,
      message: "Created successfully",
      data: result,
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      message: "Something went wrong",
    });
  }
};

// Get All
export const getAll = async (req: Request, res: Response) => {
  try {
    const result = await exampleTableService.getAll();

    res.status(200).json({
      success: true,
      message: "Retrieved successfully",
      data: result,
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      message: "Something went wrong",
    });
  }
};

// Get Single
export const getSingle = async (req: Request, res: Response) => {
  try {
    const { id } = req.params;
    const result = await exampleTableService.getSingle(id);

    res.status(200).json({
      success: true,
      message: "Retrieved successfully",
      data: result,
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      message: "Something went wrong",
    });
  }
};

// Update
export const update = async (req: Request, res: Response) => {
  try {
    const { id } = req.params;
    const payload = req.body;
    const result = await exampleTableService.update(id, payload);

    res.status(200).json({
      success: true,
      message: "Updated successfully",
      data: result,
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      message: "Something went wrong",
    });
  }
};

// Delete
export const remove = async (req: Request, res: Response) => {
  try {
    const { id } = req.params;
    const result = await exampleTableService.remove(id);

    res.status(200).json({
      success: true,
      message: "Deleted successfully",
      data: result,
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      message: "Something went wrong",
    });
  }
};
```

### 4.3 exampleTableService.ts

**File:** `src/modules/exampleTableService.ts`

**Responsibilities:**
- Handle business logic.
- Perform database operations using Prisma.
- Execute database queries.
- Return results to the controller.
- Keep database operations separate from HTTP handling.

```typescript
import prisma from "../lib/prisma";

// Create
export const create = async (payload: any) => {
  const result = await prisma.exampleTable.create({
    data: payload,
  });

  return result;
};

// Get All
export const getAll = async () => {
  const result = await prisma.exampleTable.findMany();

  return result;
};

// Get Single
export const getSingle = async (id: string) => {
  const result = await prisma.exampleTable.findUnique({
    where: { id },
  });

  return result;
};

// Update
export const update = async (id: string, payload: any) => {
  const result = await prisma.exampleTable.update({
    where: { id },
    data: payload,
  });

  return result;
};

// Delete
export const remove = async (id: string) => {
  const result = await prisma.exampleTable.delete({
    where: { id },
  });

  return result;
};
```

## 5. Request Flow

```text
Client Request
      |
      v
app.ts
      |
      v
routes/routes.ts
      |
      v
exampleTable.route.ts
      |
      v
exampleTable.controller.ts
      |
      v
exampleTableService.ts
      |
      v
Prisma / Database
      |
      v
Controller Response
      |
      v
Client
```

## 6. File Responsibilities Summary

| File | Responsibility |
|------|----------------|
| app.ts | Express application and global middleware configuration |
| routes.ts | Centralized module route registration |
| exampleTable.route.ts | API endpoint definitions |
| exampleTable.controller.ts | HTTP request and response handling |
| exampleTableService.ts | Business logic and database operations |

**Important Notes:**
- Routes should only define endpoints and connect controllers.
- Controllers should handle HTTP requests and responses.
- Services should contain business logic and database operations.
- Services should not depend on Express Request or Response objects.
- Use appropriate TypeScript types instead of `any` in actual implementation.
- Keep the architecture consistent across all modules.

This structure makes the application easier to maintain, extend, and scale as new modules are added.