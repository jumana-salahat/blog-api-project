# Blog API Project

## Project Description
This is a simple backend application built using Express.js and Sequelize ORM.
It demonstrates models, relationships, and full CRUD operations.

## Technologies Used
- Node.js
- Express.js
- Sequelize
- MySQL
- Sequelize CLI

## Models

### User
- id
- name
- email

### Post
- id
- title
- content
- userId

## Relationship
- One User has many Posts
- One Post belongs to one User

## Setup Instructions
1. Clone the repository
2. Run:
   npm install
3. Configure the database in:
   config/config.json
4. Create the database:
   npx sequelize-cli db:create
5. Run migrations:
   npx sequelize-cli db:migrate

## How to Run
npm run dev

## API Endpoints

### Users
- POST /users
- GET /users
- GET /users/:id
- PUT /users/:id
- DELETE /users/:id

### Posts
- POST /posts
- GET /posts
- GET /posts/:id
- PUT /posts/:id
- DELETE /posts/:id

## Sample Request for Creating User
POST /users

```json
{
  "name": "Juman",
  "email": "juman@test.com"
}