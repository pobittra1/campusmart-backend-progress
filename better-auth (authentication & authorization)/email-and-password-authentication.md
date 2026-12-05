# Email & Password Authentication

This module handles user registration and login using Better Auth's Email & Password authentication.

## Features

- User registration with email and password
- User login with email and password
- Email verification
- Automatic session management
- Account status validation before session creation

## 1. Sign Up Email

Better Auth's `auth.api.signUpEmail()` handles user registration.

### Implementation

```ts
const registerUser = async (payload: IRegisterUser) => {
  const { name, email, password } = payload;

  const data = await auth.api.signUpEmail({
    body: {
      name,
      email,
      password,
    },
  });

  return data.user;
};
```

### Registration Rules

- Name, email and password are required.
- User role is assigned by the backend.
- Users cannot assign themselves privileged roles.
- Email verification is required before login.
- Password hashing is handled automatically by Better Auth.

## 2. Sign In Email

Better Auth's `auth.api.signInEmail()` handles user login.

### Implementation

```ts
const logInUser = async (payload: ILogInUser) => {
  const { email, password } = payload;

  const data = await auth.api.signInEmail({
    body: {
      email,
      password,
    },
  });

  return data.user;
};
```

### Login Rules

- Email and password are required.
- Email must be verified before login.
- Blocked accounts cannot create a session.
- Deleted accounts cannot create a session.
- Additional account validation is performed before session creation.

## 3. Better Auth Configuration

```ts
emailAndPassword: {
  enabled: true,
  requireEmailVerification: true,
  autoSignIn: false,
},
```

## 4. Database Hooks

Database hooks validate the user's account status before creating a session.

### Implementation in auth.ts

```ts
import { APIError } from "better-auth/api";
import {
  UserRole,
  UserStatus,
} from "../../generated/prisma/client";

// Inside betterAuth() configuration

databaseHooks: {
  session: {
    create: {
      before: async (session) => {
        const user = await prisma.user.findUnique({
          where: {
            id: session.userId,
          },
          select: {
            role: true,
            status: true,
          },
        });

        if (!user) {
          throw new APIError("UNAUTHORIZED", {
            message: "User not found!",
          });
        }

        if (user.status === UserStatus.BLOCKED) {
          throw new APIError("FORBIDDEN", {
            message: "Your account has been blocked!",
          });
        }

        if (user.status === UserStatus.DELETED) {
          throw new APIError("FORBIDDEN", {
            message: "Your account has been deleted!",
          });
        }

        return {
          data: session,
        };
      },
    },
  },
},
```

### Validation Rules

| Condition | Action |
|---|---|
| User not found | Reject |
| BLOCKED account | Reject |
| DELETED account | Reject |
| Valid account | Allow session creation |

## 5. Authentication Flow

### Registration

1. User submits registration information.
2. Backend receives the request.
3. Better Auth creates the account.
4. Verification email is sent.
5. User verifies their email.
6. User can log in.

### Login

1. User submits email and password.
2. Better Auth validates credentials.
3. Email verification is checked.
4. Database hooks validate account status.
5. Valid users receive an authenticated session.

## Important Notes

- Never accept privileged user roles directly from the frontend.
- Never trust frontend-provided account status.
- Do not manually hash passwords.
- Do not manually create authentication sessions.
- Better Auth handles password hashing, credential verification and session management.
- Keep authentication logic inside the authentication module.
