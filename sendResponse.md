# Centralized API Response (sendResponse)

This project uses a centralized `sendResponse` utility to maintain a consistent API response structure across all modules.

## 1. Project Structure

```text
src/
├── shared/
│   └── sendResponse.ts
│
├── modules/
│   ├── exampleTable.route.ts
│   ├── exampleTable.controller.ts
│   └── exampleTableService.ts
│
├── routes/
│   └── routes.ts
│
├── app.ts
└── server.ts
```

## 2. sendResponse.ts

**File:** `src/shared/sendResponse.ts`

**Responsibilities:**
- Centralize API response formatting.
- Maintain a consistent response structure.
- Handle HTTP status codes, success status, messages, and response data.
- Reduce repetitive response code in controllers.

```typescript
import { Response } from "express";

interface IResponse<T> {
  statusCode: number;
  success: boolean;
  message: string;
  data?: T;
}

const sendResponse = <T>(res: Response, payload: IResponse<T>) => {
  res.status(payload.statusCode).json({
    success: payload.success,
    message: payload.message,
    data: payload.data ?? null,
  });
};

export default sendResponse;
```

## 3. Using sendResponse in Controller

**File:** `src/modules/exampleTable.controller.ts`

Import the centralized response utility:

```typescript
import sendResponse from "../shared/sendResponse";
```

Example usage:

```typescript
import { Request, Response } from "express";
import * as exampleTableService from "./exampleTableService";
import sendResponse from "../shared/sendResponse";

// Create
export const create = async (req: Request, res: Response) => {
  try {
    const result = await exampleTableService.create(req.body);

    sendResponse(res, {
      statusCode: 201,
      success: true,
      message: "Created successfully",
      data: result,
    });
  } catch (error) {
    sendResponse(res, {
      statusCode: 500,
      success: false,
      message: "Something went wrong",
    });
  }
};
```

## 4. API Response Structure

### Success Response

HTTP Status: `201 Created`

```json
{
  "success": true,
  "message": "Created successfully",
  "data": {
    "id": "123",
    "name": "Example"
  }
}
```

### Error Response

HTTP Status: `500 Internal Server Error`

```json
{
  "success": false,
  "message": "Something went wrong",
  "data": null
}
```

## 5. Function Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| res | Response | Express response object |
| statusCode | number | HTTP status code |
| success | boolean | Indicates request success or failure |
| message | string | Response message |
| data | T or null | Response payload |

## 6. Benefits

- Consistent API response structure.
- Reusable response utility.
- Less repetitive code in controllers.
- Easier maintenance and debugging.
- Better code organization.
- Supports generic TypeScript response data.

**Important:** Use `sendResponse` in controllers instead of writing `res.status().json()` repeatedly. Keep HTTP response handling inside controllers and business logic inside services.