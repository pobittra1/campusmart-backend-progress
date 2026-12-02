# Better Auth Installation & Setup

## 1. Install Better Auth

Install Better Auth using Bun.

```bash
bun add better-auth
```

## 2. Create Auth Configuration File

Create a separate `auth.ts` file inside `src/app/lib`.

Project structure:

```text
src/
└── app/
    └── lib/
        └── auth.ts
```

## 3. Generate Better Auth Prisma Schema

Generate the authentication-related Prisma models using the Better Auth CLI.

```bash
bunx @better-auth/cli generate --output ./prisma/schema/auth.prisma --config ./src/app/lib/auth.ts
```

- `--output`: Specifies the generated Prisma schema file path.
- `--config`: Specifies the Better Auth configuration file path.
- `auth.prisma`: Keeps authentication models separate from other Prisma schema files.

## 4. Format and Validate Prisma Schema

```bash
bunx prisma format

bunx prisma validate
```

## 5. Run Database Migration

Create and apply the authentication migration.

```bash
bunx prisma migrate dev --name setup_auth
```

## 6. Generate Prisma Client

```bash
bunx prisma generate
```

## Notes

- Keep authentication models inside `prisma/schema/auth.prisma`.
- Keep Better Auth configuration inside `src/app/lib/auth.ts`.
- Keep authentication schema separate from application-specific schemas.
- Review generated schema changes before running migrations.