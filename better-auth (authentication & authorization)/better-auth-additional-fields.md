## 7. Configure Additional User Fields

Add custom fields to the Better Auth User model inside `user.additionalFields` in `src/app/lib/auth.ts`.

```typescript
user: {
  additionalFields: {
    phone: {
      type: "string",
      required: false,
      input: true,
      // Optional contact number.
    },
    role: {
      type: "string",
      required: true,
      defaultValue: "STUDENT",
      input: false,
      // Default user role. Managed by the server.
    },
    sellerStatus: {
      type: "string",
      required: true,
      defaultValue: "NOT_APPLIED",
      input: false,
      // Tracks seller application and approval status.
    },
    status: {
      type: "string",
      required: true,
      defaultValue: "ACTIVE",
      input: false,
      // Controls user account status.
    },
    campusId: {
      type: "string",
      required: true,
      input: true,
      // Foreign key referencing Campus.id.
    },
    needPasswordChange: {
      type: "boolean",
      required: true,
      defaultValue: false,
      input: false,
      // Indicates whether the user must change their password.
    },
    isDeleted: {
      type: "boolean",
      required: true,
      defaultValue: false,
      input: false,
      // Indicates whether the account is soft-deleted.
    },
    deletedAt: {
      type: "date",
      required: false,
      input: false,
      // Stores the account deletion timestamp.
    },
  },
},
```

**Notes:**
- `input: true` allows client-provided values.
- `input: false` keeps fields controlled by the server.
- Enum-based fields use `string` in Better Auth and should match the Prisma enum values.
- Foreign key relations must be defined separately in the Prisma schema.

## 8. Generate Updated Prisma Schema

```bash
bunx @better-auth/cli generate --output ./prisma/schema/auth.prisma --config ./src/app/lib/auth.ts
```

## 9. Format and Validate Schema

```bash
bunx prisma format
bunx prisma validate
```

## 10. Run Database Migration

```bash
bunx prisma migrate dev --name add_user_additional_fields
```

## 11. Generate Prisma Client

```bash
bunx prisma generate
```