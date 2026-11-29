# CampusMart Backend – Initial Server Setup

## 1. Initialize Git

```bash
git init
git branch -M main
```

## 2. Create .gitignore

```bash
touch .gitignore
```

```gitignore
node_modules/
.env
.env.*
!.env.example
dist/
```

## 3. Create Feature Branch

```bash
git switch -c feature/server-setup
```

## 4. Initialize Bun Project

```bash
bun init
```

This initializes the Bun project and generates the package.json file.

No need to run `tsc --init`. Create or update `tsconfig.json` manually.

## 5. Install Dependencies

Production dependencies:

```bash
bun add express cors dotenv
```

Development dependencies:

```bash
bun add -d typescript tsx @types/node @types/express @types/cors
```

Install ESLint:

```bash
bun add -d eslint @eslint/js typescript-eslint globals
```

## 6. Configure TypeScript

Create `tsconfig.json` in the root directory.

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "rootDir": "./src",
    "outDir": "./dist",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  },
  "include": ["src"],
  "exclude": ["node_modules", "dist"]
}
```

## 7. Configure package.json

Add `"type": "module"` and configure the scripts.

```json
{
  "type": "module",
  "scripts": {
    "dev": "tsx watch src/server.ts",
    "build": "tsc",
    "start": "node dist/server.js",
    "type-check": "tsc --noEmit",
    "lint": "eslint ."
  }
}
```

Keep the existing dependencies and devDependencies.

## 8. Create Project Directories

```bash
mkdir src
mkdir src/lib
mkdir src/modules
```

Create the following files:

```text
src/
├── app.ts
└── server.ts
```

## 9. Environment Configuration

### .env

```env
PORT=5000
NODE_ENV=development
```

### .env.example

```env
PORT=5000
NODE_ENV=development
```


## 12. Express Application Setup

### src/app.ts

Configure Express application and global middlewares.

```typescript
import express from "express";
import cors from "cors";

const app = express();

// Middlewares
app.use(cors());
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

export default app;

```

## 13. Server Bootstrap Setup

### src/server.ts

Create a bootstrap function to initialize and start the server.

```typescript
import "dotenv/config";
import app from "./app.js";

const PORT = Number(process.env.PORT) || 5000;

const bootstrap = async (): Promise<void> => {
  try {
    const server = app.listen(PORT, () => {
      console.log(`CampusMart server running on port ${PORT}`);
    });

    server.on("error", (error) => {
      console.error("Server startup failed:", error);
      process.exit(1);
    });
  } catch (error) {
    console.error("Bootstrap failed:", error);
    process.exit(1);
  }
};

void bootstrap();

```

## 14. ESLint Configuration

### eslint.config.mjs

Configure ESLint with TypeScript support.

```javascript
import js from "@eslint/js";
import globals from "globals";
import tseslint from "typescript-eslint";

export default tseslint.config(
  {
    ignores: ["dist/**", "node_modules/**"],
  },
  js.configs.recommended,
  ...tseslint.configs.recommended,
  {
    files: ["**/*.ts"],
    languageOptions: {
      globals: globals.node,
    },
    rules: {
      "no-undef": "off",
    },
  }
);
```

## 15. Run Development Server

```bash
bun run dev
```

Expected output:

```text
CampusMart server running on port 5000
```

## 16. Type Checking

```bash
bun run type-check
```

## 17. Build Project

```bash
bun run build
```

Compiled JavaScript files will be generated inside the `dist` directory.

## 18. Run Production Build

```bash
bun run start
```

## 19. Run ESLint

Check project code:

```bash
bun run lint
```

## 20. Test Health Check API

**Method:** GET

**Endpoint:**

```text
http://localhost:5000/api/v1/health
```

**Expected Response:**

```json
{
  "success": true,
  "message": "CampusMart server is running!"
}
```

## 21. Git Commit and Push

```bash
git add .
git commit -m "chore: setup express typescript server"
git push -u origin feature/server-setup
```

## Final Project Structure

```text
campusmart-backend/
│
├── src/
│   ├── app.ts
│   └── server.ts
│
├── .env
├── .env.example
├── .gitignore
├── eslint.config.mjs
├── package.json
├── bun.lock
└── tsconfig.json

## Development Checklist

- Initialize Git repository
- Create feature branch
- Initialize Bun project
- Install Express and dependencies
- Configure TypeScript
- Configure environment variables
- Create config directory
- Create lib directory
- Create modules directory
- Configure Express application
- Implement server bootstrap function
- Configure ESLint
- Setup development script
- Test health check endpoint
- Verify TypeScript type checking
- Verify production build
- Commit and push changes

**Status:** Initial server setup in progress.