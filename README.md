# API-Testing-Project
API testing using Postman
# E-Commerce API Testing Project

## 📌 Overview

This project demonstrates API testing using Postman for a user management system. It covers authentication, CRUD operations, chaining, and validation.

## 🛠️ Tools Used

* Postman
* Newman (for CLI execution)
* GitHub

## 🔑 Features Covered

* Authentication (Login API with token handling)
* CRUD Operations (Create, Read, Update, Delete)
* API Chaining (token & user_id)
* Response Validation using test scripts
* Status code validation
* Negative testing scenarios (planned)

## 🔄 API Flow

1. Login → Get Token
2. Create User → Store user_id
3. Get User → Validate response
4. Update User → Verify update
5. Delete User → Cleanup

## 📂 Project Structure

* Collection with organized folders (Auth, User APIs)
* Reusable variables using collection variables

## 🚀 Future Enhancements

* Data-driven testing using JSON/CSV
* CI/CD integration using Newman
* Advanced validation scripts
