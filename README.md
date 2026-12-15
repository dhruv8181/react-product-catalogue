# React Product Catalogue

A product listing app built with React. Users can search products, filter by category and view product details. Data is fetched from a public REST API.

**Tech stack:** React.js, JavaScript (ES6+), REST API (fetch), CSS

## Features
- **Search bar** - filters products by name as you type
- **Category filter** - show products from one category at a time
- **Reusable `ProductCard` component** - image, title, price and rating
- **API states handled:**
  - Loading - spinner while data is fetched
  - Empty - message when no product matches the search
  - Error - friendly message with a retry button if the request fails

## Component structure
```
App
├── SearchBar
├── CategoryFilter
└── ProductList
    └── ProductCard
```

## React concepts used
- `useState` for search text, selected category and product data
- `useEffect` to fetch data when the page loads
- Props to pass data from parent to child components
- Conditional rendering for loading, empty and error states

## What I learned
Working with REST APIs in React, splitting UI into reusable components, and handling every state of a network request.

---
Part of my portfolio: [github.com/dhruv8181](https://github.com/dhruv8181)
