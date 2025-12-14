# Sweet Shop Management System

## Project Overview
This project is a Sweet Shop Management System built using Spring Boot.
It provides REST APIs to manage sweets, inventory, and basic authentication.

The focus of this implementation is backend development, database integration,
and RESTful API design.

---

## Tech Stack
- Java 21
- Spring Boot
- Spring Data JPA
- H2 Database
- Maven
- Git & GitHub

---

## Features Implemented

### Authentication
- User Registration API
- User Login API
- JWT token generation (simplified)

### Sweet Management
- Add new sweet
- View all sweets
- Search sweets by name, category, and price range
- Update sweet details
- Delete sweet

### Inventory Management
- Purchase sweet (decreases stock)
- Restock sweet (increases stock)

---

## API Endpoints

### Auth
- POST `/api/auth/register`
- POST `/api/auth/login`

### Sweets
- POST `/api/sweets`
- GET `/api/sweets`
- GET `/api/sweets/search`



Database

H2 database is used for persistence via Spring Data JPA.

My AI Usage

I used ChatGPT as an AI assistant during development for:

Generating boilerplate code for controllers and repositories

Debugging Spring Boot and API issues

Improving error handling and API structure

Guidance on Git usage and commit practices

AI helped speed up development, while all integration, testing,
and final decisions were done manually.


Notes

Due to limited time, authentication security was implemented in a simplified form.
The primary focus was on implementing complete and correct business logic
for sweet and inventory management.

---

After pasting this:

1️⃣ **Save the file (Ctrl + S)**  
2️⃣ Then run:
```bash
git add README.md
git commit -m "docs: add README with setup instructions and AI usage

Co-authored-by: ChatGPT <AI@users.noreply.github.com>"
