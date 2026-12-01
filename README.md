# QuickExpense: Personal Expense Tracker

A full-stack Java web application for tracking personal finances: expenses, income, budgets, recurring payments and savings goals, with charts, PDF and Excel reports, and automated monthly summary emails.

## Features

- **Accounts:** registration, sign-in and session handling, plus a forgot-password flow with email reset links
- **Expenses:** add, edit, delete and filter expenses by category (food, bills, travel, health and more), with custom tags
- **Income and budgets:** record income and set monthly budgets per category, with progress tracking
- **Recurring expenses:** define repeating payments such as rent and subscriptions
- **Savings goals:** set targets and track progress towards them
- **Dashboard:** spending breakdowns and trends drawn with Chart.js
- **Reports:** export monthly summaries as PDF (OpenPDF) or Excel (Apache POI)
- **CSV import:** bulk-load expenses from a bank or spreadsheet export
- **Multi-currency display:** set a preferred currency per user
- **Monthly email reports:** a background scheduler emails each user an automated spending analysis at the start of each month

## Tech stack

| Layer | Technology |
|---|---|
| Language | Java 22 |
| Web | Jakarta Servlets 6, JSP + JSTL |
| Database | PostgreSQL (JDBC with the DAO pattern) |
| Reports | OpenPDF, Apache POI, OpenCSV |
| Email | Jakarta Mail (Angus Mail) over SMTP |
| Testing | JUnit 5, Mockito |
| Build and run | Maven, Tomcat 10 via the Cargo plugin |

## Project structure

```
src/main/java/com/expensetracker/
  dao/          Data access objects, one per entity (expenses, income, budgets, goals, tags...)
  model/        Domain classes
  servlets/     HTTP controllers
  util/         DB connection, password hashing, PDF/Excel generators, email, monthly scheduler
  listeners/    App startup hook (starts the monthly report scheduler)
src/main/webapp/  JSP views, CSS, images
src/test/java/    Unit tests for models, DAOs and servlets, plus an end-to-end integration test
quickexpense.sql  Core database schema
migrate.sql       Additional tables and columns
```

## Running locally

**Prerequisites:** JDK 22, Maven, PostgreSQL

1. **Create the database**
   ```bash
   createdb quickexpense
   psql -d quickexpense -f quickexpense.sql   # core tables: users, expenses, budgets
   psql -d quickexpense -f migrate.sql        # income, recurring expenses, goals, tags, password resets
   ```
2. **Configure it.** Copy the example config and fill in your values:
   ```bash
   cp src/main/resources/db.properties.example src/main/resources/db.properties
   ```
   `db.properties` is git-ignored, so your credentials stay on your machine. Email features need a Gmail [app password](https://support.google.com/accounts/answer/185833).
3. **Build and run** (Maven starts Tomcat 10 for you):
   ```bash
   mvn clean package cargo:run
   ```
   Then open http://localhost:8080/PersonalExpenseTracker

## Tests

```bash
mvn test
```

Tests cover the model classes, each DAO, the main servlets (with Mockito mocks for requests and sessions) and an end-to-end flow. DAO and integration tests use the database configured in `src/test/resources/db.properties`.

## Possible improvements

- Switch password hashing from unsalted SHA-256 to a salted, slow algorithm such as BCrypt
- Add CSRF protection to forms
- Containerise the app and database with Docker Compose
