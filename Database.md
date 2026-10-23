##  Database & Schema Architecture

We use **PostgreSQL** as the relational database and **TypeORM** as the Object-Relational Mapper (ORM).

### How Schema Management Works:
1. **Modular Domain Entities:** Each module defines the database tables it owns inside its own `entities/` folder (e.g. `User`, `Otp`, `Course`, `Topic`, `TutoringSession`, `StudyPartnerMatch`, `Material`, `Review`, `Report`, `Notification`).
2. **Centralized Data Source:** `src/database/data-source.ts` registers all 11 entities and provides the database connection for both the running NestJS app and TypeORM CLI migrations.
3. **Automatic Synchronization in Development:** In `.env`, `DB_SYNCHRONIZE=true` automatically updates PostgreSQL tables when you edit entities during local development.
