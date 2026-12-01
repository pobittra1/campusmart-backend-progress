# Catch Async

**File Location:** `src/shared/catchAsync.ts`

A reusable higher-order function that handles errors in asynchronous Express controllers and forwards them to the centralized global error handler.

## Implementation

```ts
import { Request, Response, NextFunction, RequestHandler } from "express";

const catchAsync = (fn: RequestHandler): RequestHandler => {
  return (req: Request, res: Response, next: NextFunction) => {
    Promise.resolve(fn(req, res, next)).catch((error) => {
      next(error);
    });
  };
};

export default catchAsync;
```

## Usage in Controller

```ts
import catchAsync from "../../shared/catchAsync";

const updateCampus = catchAsync(async (req, res) => {
  const { campusId } = req.params;

  const campus = await campusService.updateCampus(
    campusId,
    req.body
  );

  sendResponse(res, {
    statusCode: 200,
    success: true,
    message: "Campus updated successfully!",
    data: campus,
  });
});
```

## How It Works

1. Receives an asynchronous controller function as an argument.
2. Executes the controller function.
3. Uses `Promise.resolve()` to handle its returned promise.
4. Catches any rejected promise or asynchronous error.
5. Forwards the error to the next middleware using `next(error)`.
6. The global error handler processes the error and sends the appropriate response.

## Benefits

- Eliminates repetitive `try-catch` blocks in controllers.
- Keeps controller code clean and readable.
- Centralizes asynchronous error handling.
- Improves maintainability and consistency across modules.

**Note:** `catchAsync` only forwards errors. Actual error responses should be handled by the centralized global error-handling middleware.