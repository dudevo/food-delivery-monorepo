# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a food delivery platform built as a Turborepo monorepo with multiple applications and packages. The project includes customer-facing apps, admin panels, restaurant management, courier tracking, affiliate systems, and a backend API.

## Architecture

### Applications
- **angular-admin** (port 4200): Angular-based admin panel for platform management
- **nestjs-backend** (port 5001): NestJS API server providing core backend services with Swagger docs at `/docs`
- **nextjs-couriers** (port 3000): Next.js app for courier management and tracking
- **nextjs-customer** (port 3001): Next.js customer-facing storefront
- **react-affiliate** (port 5173): React/Vite app for affiliate program management
- **react-restaurants** (port 5174): React/Vite app for restaurant partners

### Shared Packages
- **@repo/eslint-config**: Centralized ESLint configurations with framework-specific exports
- **@repo/ui**: Shared React component library with dual CJS/ESM builds
- **@repo/logger**: Isomorphic logging utility
- **@repo/typescript-config**: Shared TypeScript configurations
- **@repo/jest-presets**: Jest testing configurations

## Development Commands

### Root-level Commands (use these for multi-app operations)
```bash
# Development
pnpm dev                    # Start all apps in development mode
pnpm build                  # Build all apps and packages
pnpm test                   # Run tests across all packages
pnpm lint                   # Lint all packages
pnpm check-types           # Type-check all packages
pnpm format                # Format code with Prettier

# Utilities
pnpm clean                 # Clean build artifacts

# Targeted Development (run specific app/package)
pnpm dev --filter nextjs-customer        # Run only customer app
pnpm build --filter nestjs-backend       # Build only backend
pnpm test --filter @repo/ui             # Test only UI package
pnpm lint --filter react-restaurants    # Lint only restaurants app
```

### Application-specific Commands
Navigate to specific app directories for targeted development:

**Angular Admin** (`apps/angular-admin/`):
```bash
pnpm dev          # ng serve
pnpm build        # ng build
pnpm test         # ng test (Karma + Jasmine)
```

**NestJS Backend** (`apps/nestjs-backend/`):
```bash
pnpm dev          # nest start --watch
pnpm build        # nest build
pnpm test         # jest (all unit tests)
pnpm test:watch   # jest --watch (watch mode)
pnpm test:e2e     # jest --config ./test/jest-e2e.json
pnpm test:cov     # jest --coverage
pnpm lint         # eslint with --fix

# Database migrations (TypeORM)
pnpm migration:generate -n MigrationName    # Generate migration from entities
pnpm migration:create -n MigrationName      # Create empty migration
pnpm migration:run                           # Run pending migrations
pnpm migration:revert                        # Revert last migration
```

**Next.js Apps** (`apps/nextjs-*`):
```bash
pnpm dev          # next dev --turbopack
pnpm build        # next build --turbopack
pnpm start        # next start
pnpm lint         # eslint
```

**React/Vite Apps** (`apps/react-*`):
```bash
pnpm dev          # vite
pnpm build        # tsc -b && vite build
pnpm preview      # vite preview
pnpm lint         # eslint
```

**UI Package** (`packages/ui/`):
```bash
pnpm build        # bunchee (dual build system)
pnpm dev          # bunchee --watch
pnpm check-types  # tsc --noEmit
pnpm test         # jest with browser preset
```

## Technology Stack

- **Package Manager**: pnpm with workspaces
- **Build System**: Turborepo for task orchestration
- **Frontend Frameworks**: Angular 20, Next.js 15, React 19, Vite 7
- **Backend**: NestJS 11 with Express
- **Testing**: Jest, Karma/Jasmine (Angular)
- **Styling**: Sass support across applications
- **TypeScript**: Version 5.x across all packages
- **Linting**: ESLint 9 with framework-specific configurations

## Build Dependencies

The Turborepo task pipeline ensures:
- Shared packages build before applications
- Type checking and linting depend on builds
- Development servers wait for dependency builds

## Authentication & Authorization

The NestJS backend implements JWT-based authentication with role-based access control:

**User Roles:**
- `ADMIN` - Platform administrator with full system access
- `COURIER` - Delivery personnel (starts as PENDING_VERIFICATION)
- `RESTAURANT_ADMIN` - Restaurant partner administrators with granular permissions
- `CUSTOMER` - End users ordering food
- `AFFILIATE` - Affiliate program participants

**Authentication Flow:**
- Registration via role-specific endpoints: `/auth/register/{customer|courier|restaurant-admin|affiliate|admin}`
- Login returns JWT token (1 day expiration by default)
- Protected endpoints require `Authorization: Bearer <token>` header
- Guards: `JwtAuthGuard` validates token, `RolesGuard` checks user role

**Password Requirements:**
- Minimum 8 characters with uppercase, lowercase, number, and special character
- Passwords hashed with bcrypt (10 salt rounds)

## Database Configuration

- **Database**: PostgreSQL with TypeORM
- **Default Port**: 5433 (non-standard for local development)
- **Connection**: Configure via environment variables (see Environment Setup below)
- **Migrations**: Production uses `migrationsRun: true`; development can use synchronize (disabled by default)
- **Entities**: User, CustomerProfile, CourierProfile, RestaurantProfile, AffiliateProfile (cascade deletes)

## Environment Setup

Copy `.env.example` to `.env.local` and configure:

**Required Variables:**
```bash
# Database
DB_HOST=localhost
DB_PORT=5433
DB_USER=postgres
DB_PASSWORD=<your-password>
DB_NAME=food-delivery-nest-db

# Authentication
JWT_SECRET=<strong-secret-key>  # NEVER use default in production

# CORS
CORS_ORIGIN=http://localhost:3000,http://localhost:4200,http://localhost:3001
```

**Optional Third-Party Services:**
- Stripe (payment processing)
- Google Maps API (location services)
- Twilio (SMS notifications)
- SendGrid (email)
- Cloudinary (image uploads)
- Redis (caching)
- Sentry (error tracking)

## Git Commit Conventions

Follow [Conventional Commits](https://conventionalcommits.org/) format:
- `feat:` - New features
- `fix:` - Bug fixes
- `docs:` - Documentation changes
- `style:` - Code style changes (formatting, no logic change)
- `refactor:` - Code refactoring
- `test:` - Test additions/modifications
- `chore:` - Maintenance tasks (dependencies, build config)

Example: `feat(nextjs-customer): add shopping cart functionality`

## Key Development Notes

- All applications use TypeScript
- Next.js apps are configured with Turbopack for faster builds
- The UI package uses bunchee for dual CJS/ESM output
- ESLint configurations are shared via @repo/eslint-config with framework-specific exports
- The backend uses Jest for unit and e2e testing
- Angular app uses Karma + Jasmine for testing
- Backend API documentation available at http://localhost:5001/docs (Swagger)