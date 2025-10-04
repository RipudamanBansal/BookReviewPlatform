# Project To-Do List — BookReviewPlatform

Last updated: October 4, 2025

This file mirrors the working todo list used during development.

- [x] Design project & schemas
  - High-level architecture, Mongoose schemas for User, Book, Review, API contract (endpoints, request/response shapes), env variables. Deliverable: schema definitions and API spec in the chat for review.
- [-] Create backend skeleton
  - Initialize Node/Express project with folder structure: /backend/{models,controllers,routes,middleware,config}. Add package.json and required deps (express, mongoose, bcrypt, jsonwebtoken, dotenv). Deliverable: list of commands and files to create.
- [ ] Implement authentication
  - Signup/login routes, password hashing with bcrypt, JWT token issuance, auth middleware to protect routes. Deliverable: controller and middleware code snippets and route definitions.
- [ ] Book CRUD API
  - Create endpoints to add/read/update/delete books. Enforce only creator can edit/delete. Pagination (5 per page) on list endpoint. Deliverable: controllers, routes, and query examples.
- [ ] Review system
  - Endpoints to add/edit/delete reviews tied to user and book. Maintain and compute average rating per book. Deliverable: review controller and aggregation/update logic.
- [ ] Frontend skeleton
  - Initialize React app, routing, context for auth, Axios setup, layout with Tailwind/Bootstrap. Deliverable: folder structure and component list.
- [ ] Frontend pages & integration
  - Implement Signup, Login, Book List (pagination), Book Details (reviews + avg rating), Add/Edit Book, Profile page. Deliverable: component code snippets and network call examples.
- [ ] Protected routes & client auth
  - Protect add/edit pages on frontend, store token in localStorage, add Axios auth header interceptor. Deliverable: ProtectedRoute component and auth flow description.
- [ ] Tests, README, and Postman
  - Add minimal API tests (e.g., auth + book create), create README with setup and API docs, and optional Postman collection. Deliverable: test plan and README outline.
- [ ] Deployment & bonus features
  - Deploy backend (Render/Heroku) and frontend (Vercel/Netlify). Add optional features like search/filter, sorting, dark mode, charts. Deliverable: deployment plan and checklist.

---

Notes:
- The `Create backend skeleton` item is currently marked as in-progress in the local plan; I can scaffold the backend files next if you want.
- Tell me if you'd like this file placed elsewhere or if you want Git commit + push automation.
