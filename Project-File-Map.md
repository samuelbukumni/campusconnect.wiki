## Where to Find What (Project File Map)

Every single concern is isolated in its own dedicated modular folder:

```text
Study-connect-Backend/
├── .env.example                     # Sample environment variables (Copy to .env)
├── agent.md                         # Agent memory & technical decisions log
├── PRD_TECHNICAL_SPEC.md            # Complete Product & Technical Specification
├── README.md                        # This project guide
├── nest-cli.json                    # NestJS CLI configuration
├── package.json                     # Dependencies and npm scripts
├── tsconfig.json                    # TypeScript compiler config & module path aliases
│
└── src/
    ├── main.ts                      # Application entry point (starts server, Swagger docs, global pipes)
    ├── app.module.ts                # Root module that bundles all submodules together
    ├── app.controller.ts            # Root controller (contains health check endpoint)
    ├── app.service.ts               # Root service
    │
    ├── common/                      # Reusable helpers used across all modules
    │   ├── decorators/              # Custom decorators (@CurrentUser(), @Public())
    │   ├── filters/                 # Error handling (AllExceptionsFilter)
    │   ├── guards/                  # Route guards (JwtAuthGuard)
    │   ├── interceptors/            # Response transformers (TransformInterceptor)
    │   └── interfaces/              # Shared TypeScript interfaces (ApiResponse<T>)
    │
    ├── config/                      # Typed configuration loaders (app, database, jwt)
    │
    ├── database/                    # Database setup
    │   ├── base.entity.ts           # Base model (provides id as UUID, createdAt, updatedAt)
    │   ├── data-source.ts           # TypeORM DataSource used for CLI migrations
    │   └── migrations/              # Database migration SQL files
    │
    └── modules/                     # Business domain modules
        ├── auth/                    # Registration, Login, Resend OTP & JWT
        ├── users/                   # Student profiles, roles, and courses
        ├── courses/                 # Course & topic catalog, search, demand stats
        ├── tutoring/                # 1-on-1 & group sessions, scheduling, pairing
        ├── partners/                # Study & reading partner matching & reshuffling
        ├── materials/               # Shared notes, summaries, and past questions
        ├── reviews/                 # Tutor ratings, stats & testimonials
        ├── reports/                 # Safety & inappropriate conduct reporting
        └── notifications/           # In-app student alerts & reminders
```

