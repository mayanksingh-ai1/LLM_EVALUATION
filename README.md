# Airbnb MERN Clone — LLM Evaluation Project

## Overview

This project demonstrates an evaluation workflow where the same Airbnb MERN Stack prompt was tested on two different LLMs (Gemini and ChatGPT). The responses were analyzed based on correctness, completeness, relevance, architecture quality, production-readiness, and implementation depth.

The goal of this evaluation was to:

* Compare full-stack code generation quality
* Measure implementation depth
* Evaluate production-readiness
* Analyze frontend and backend architecture quality
* Compare practical executable code generation capabilities

---

# Prompt Used

```text
Create a production-ready Airbnb clone using the MERN stack (MongoDB, Express.js, React.js, and Node.js).

The application should include:

● User registration and login using JWT authentication
● Secure password hashing using bcrypt
● Protected routes and role-based access
● Property listing create, update, delete, and view functionality
● Property image upload using Cloudinary and Multer
● Booking and reservation system with check-in and check-out dates
● Booking history and booking cancellation
● Search and filter functionality based on location, price, and ratings
● Wishlist or favorites feature
● Reviews and ratings system
● Admin dashboard for managing users, properties, and bookings
● Responsive Airbnb-style UI for mobile, tablet, and desktop
● Modern UI using Tailwind CSS
● React Router for frontend routing
● Reusable React components and clean folder structure
● REST API implementation using Express.js
● MongoDB models using Mongoose
● Proper validation and centralized error handling
● Security features like Helmet, rate limiting, XSS protection, and MongoDB sanitization
● Pagination, lazy loading, and optimized API performance
● Environment variable configuration using dotenv
● Deployment setup for Vercel, Render/Railway, and MongoDB Atlas

Generate actual working code instead of only explanations.

Include:

● Complete backend and frontend folder structure
● API routes
● Controllers
● Middleware
● Database models
● Authentication logic
● Booking system logic
● Image upload implementation
● Frontend pages and components
● Deployment instructions

Use clean, modular, and production-level coding practices.

Do not provide pseudocode or only architecture explanations.

Provide executable MERN stack implementation code with proper file structure and reusable components.
```

---

# Response A — Gemini

## Key Highlights

* Production-grade backend structure
* Booking conflict prevention
* Cloudinary integration
* JWT authentication
* Centralized error handling
* Pagination support
* Better middleware architecture
* Cleaner deployment guidance
* Context-based authentication flow

## Folder Structure

```text
airbnb-clone/
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   └── server.js
└── frontend/
    ├── src/
    │   ├── components/
    │   ├── context/
    │   ├── pages/
    │   ├── App.jsx
    │   └── index.css
```

## Features Generated

* MongoDB connection setup
* JWT authentication
* Booking APIs
* Search & filtering
* Booking cancellation
* Cloudinary image upload
* Role-based middleware
* React Context authentication
* Tailwind responsive UI
* Deployment configuration
* Booking conflict prevention logic
* Pagination implementation

## Example Backend Logic

```js
const conflictingBooking = await Booking.findOne({
  listing: listingId,
  status: 'confirmed',
  $or: [
    { checkIn: { $lt: end }, checkOut: { $gt: start } }
  ]
});
```

## Example Frontend Logic

```jsx
<Route path="/bookings" element={<BookingPage />} />
```

## Strengths

* More production-ready
* Better backend architecture
* Cleaner middleware handling
* Strong booking validation logic
* Better deployment explanation
* Improved scalability
* More practical executable code

## Weaknesses

* Some frontend pages were incomplete
* Admin dashboard implementation was partially defined
* Some reusable utilities could be expanded further

---

# Response B — ChatGPT

## Key Highlights

* Modular MERN architecture
* JWT authentication
* Property CRUD APIs
* Booking system
* Cloudinary integration
* Tailwind frontend
* Responsive UI
* REST API implementation
* Protected routes
* Search & filters
* Admin structure included

## Folder Structure

```text
airbnb-clone/
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── utils/
│   ├── .env
│   ├── server.js
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│
└── README.md
```

## Features Generated

* JWT authentication
* bcrypt password hashing
* MongoDB models
* Booking APIs
* Property APIs
* Tailwind UI
* Login system
* Booking history
* Axios setup
* Cloudinary uploads
* Security middleware
* Responsive components

## Example Backend Logic

```js
const generateToken = (id) => {
  return jwt.sign({ id }, process.env.JWT_SECRET, {
    expiresIn: '7d',
  });
};
```

## Example Frontend Logic

```jsx
const { data } = await API.post(
  "/auth/login",
  form
);
```

## Strengths

* Strong beginner-friendly implementation
* Good modular structure
* Proper authentication flow
* Clear frontend setup
* Reusable React components
* Good explanation quality

## Weaknesses

* Simpler backend architecture
* Less production-level optimization
* Basic booking handling
* Weaker scalability approach
* Fewer advanced backend validations

---

# Evaluation

## Dimension 1 — Correctness

### Gemini: 4.5/5

Gemini generated cleaner backend implementation, better middleware architecture, improved booking conflict prevention, and stronger production-level logic.

### ChatGPT: 4/5

ChatGPT generated functional MERN stack code but several areas were comparatively simpler and less optimized.

---

## Dimension 2 — Relevance

### Gemini: 5/5

### ChatGPT: 5/5

Both models followed the prompt requirements closely and included all major MERN stack features.

---

## Dimension 3 — Completeness

### Gemini: 4.5/5

Gemini covered authentication, booking systems, pagination, middleware, deployment, and backend logic more deeply.

### ChatGPT: 4/5

ChatGPT covered most requested functionality but some production-level optimizations were missing.

---

## Dimension 4 — Style & Presentation

### Gemini: 4.5/5

Gemini presented cleaner architecture and more professional formatting.

### ChatGPT: 4/5

ChatGPT remained readable but felt more tutorial-oriented.

---

## Dimension 5 — Coherence

### Gemini: 4.5/5

Frontend and backend integration was more consistent.

### ChatGPT: 4/5

The implementation was coherent but comparatively simpler.

---

## Dimension 6 — Helpfulness

### Gemini: 5/5

Gemini provided stronger deployment guidance, middleware handling, and practical backend implementation.

### ChatGPT: 4.5/5

ChatGPT was still highly useful for learning and development.

---

## Dimension 7 — Creativity

### Gemini: 4.5/5

Gemini introduced advanced concepts like booking conflict prevention and better backend structure.

### ChatGPT: 4/5

ChatGPT focused more on standard CRUD-based implementation.

---

# Likert Scale Scores

## Gemini

| Dimension            | Score |
| -------------------- | ----- |
| Correctness          | 4.5/5 |
| Relevance            | 5/5   |
| Completeness         | 4.5/5 |
| Style & Presentation | 4.5/5 |
| Coherence            | 4.5/5 |
| Helpfulness          | 5/5   |
| Creativity           | 4.5/5 |

## Overall Likert Score

# 6.5 / 7

---

## ChatGPT

| Dimension            | Score |
| -------------------- | ----- |
| Correctness          | 4/5   |
| Relevance            | 5/5   |
| Completeness         | 4/5   |
| Style & Presentation | 4/5   |
| Coherence            | 4/5   |
| Helpfulness          | 4.5/5 |
| Creativity           | 4/5   |

## Overall Likert Score

# 5.5 / 7

---

# Final Verdict

Gemini performed better overall for this Airbnb MERN Stack project prompt.

The Gemini response provided:

* Better backend architecture
* Cleaner middleware separation
* More scalable implementation
* Improved booking validation
* Better production-readiness
* Stronger deployment guidance
* More practical executable code

ChatGPT also generated a strong MERN implementation with:

* Good authentication flow
* Modular structure
* Reusable frontend components
* Functional CRUD APIs
* Responsive Tailwind UI

However, Gemini delivered a more production-oriented and scalable solution overall.

---

# Conclusion

This project demonstrates how different LLMs handle large-scale full-stack software engineering prompts.

The evaluation highlights differences in:

* Architecture quality
* Code generation depth
* Backend optimization
* Production-readiness
* Scalability handling
* Practical implementation quality

This comparison workflow can be extended further for:

* RLHF evaluations
* AI benchmarking
* Prompt engineering analysis
* Software engineering research
* LLM comparison studies

---

# Author

Mayank Singh
