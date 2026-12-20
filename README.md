# Page & Paper — Bookstore Frontend

A responsive, frontend-only bookstore catalog dashboard for Web Technologies Assignment No. 02.

## Features
- Dashboard statistics: total titles, in-stock books, out-of-stock books and catalog value.
- Book catalog with title/author search, genre filter and stock-status filter.
- Add, edit and delete book records with basic client-side validation.
- Pagination and CSV export.
- Responsive desktop, tablet and mobile layout.
- Browser localStorage persistence for demo records.

## Run locally
No build tools or package installation are required. Clone/download the repository and open `index.html` in a modern browser.

## Important: frontend-only demo
This repository currently contains only the frontend. It uses sample records and saves changes in the current browser using localStorage. It does **not** connect to Express, MongoDB or a live API. CRUD actions in this preview update browser-local demo data only.

When the backend is implemented, replace the localStorage data functions in `app.js` with requests to:
- `GET /api/books`
- `GET /api/books/:id`
- `POST /api/books`
- `PUT /api/books/:id`
- `DELETE /api/books/:id`

## Project files
- `index.html` — page structure and book form.
- `styles.css` — responsive dashboard styling.
- `app.js` — frontend interactions, demo data, filtering and pagination.

The UI includes the assignment's book fields: title, author, genre, price, published date and in-stock status. Search and pagination are demonstrated on the frontend.