# 🕸️ Stackline — Online Book Store

> **A comic-inspired online bookstore UI built with HTML and CSS.**

Stackline is a simple front-end online book store project designed with a dark comic-book aesthetic inspired by Spider-Man and symbiote-style visuals.

The project contains separate pages for **Home, Login, Registration, Catalog, and Cart**, all sharing a consistent visual design through a single CSS stylesheet.

---

## 📸 Project Overview

Stackline presents a fictional online bookstore where users can:

* 🏠 Explore the home page
* 🔐 Log in to their account
* 📝 Register as a new user
* 📚 Browse available books
* 🛒 View their shopping cart
* 💰 Check the total amount of their selected books

The interface uses animated spiders, comic-style typography, red-and-black colors, and bold card/table layouts to create a distinctive visual identity.

---

## ✨ Features

### 🏠 Home Page

The home page acts as the main navigation hub for Stackline.

It provides links to:

* **Login**
* **Registration**
* **Catalog**
* **Cart**

Each navigation card uses a comic-book-inspired layout with hover effects.

---

### 🔐 Login Page

The login page provides a basic login form containing:

* Username
* Password
* Login button
* Cancel button

The form uses semantic HTML form elements and browser autocomplete attributes.

---

### 📝 Registration Page

The registration page allows users to enter:

* Name
* Username
* Password
* Phone number
* Gender
* Languages
* Address

It demonstrates different HTML form controls including:

* Text inputs
* Password inputs
* Radio buttons
* Checkboxes
* Textarea
* Submit/reset buttons

---

### 📚 Catalog Page

The catalog displays available books as individual cards.

Currently included books:

| Book                 | Price |
| -------------------- | ----: |
| HTML5 Text Book      |  ₹500 |
| HTML & CSS Text Book |  ₹500 |

Each catalog card contains:

* Book cover
* Category/drop number
* Book title
* Price

---

### 🛒 Cart Page

The cart displays selected books in a table.

Current example:

| Book             | Price | Qty |    Amount |
| ---------------- | ----: | --: | --------: |
| HTML5            |  ₹500 |   2 |     ₹1000 |
| HTML & CSS       |  ₹500 |   1 |      ₹500 |
| **Total Damage** |       |     | **₹1500** |

The cart uses a structured HTML table with separate headings and a highlighted total row.

---

## 🎨 Design

The project follows a **black/red comic-book aesthetic**.

### Main design elements

* Dark background
* Red accent color
* Comic-style typography
* Animated spider illustrations
* Halftone background pattern
* Bold borders
* Offset red shadows
* Hover animations
* Responsive layouts

The visual theme is built around the idea of a fictional "symbiote edition" bookstore.

---

## 🛠️ Technologies Used

* **HTML5**
* **CSS3**
* **SVG**
* **CSS Animations**
* **Google Fonts**

### Fonts

The project imports:

* **Anton** for large comic-style headings
* **Space Grotesk** for general text
* **JetBrains Mono** for labels and technical-style text

---

## 📁 Project Structure

```text
Stackline/
│
├── index.html
├── login.html
├── registration.html
├── cartlog.html
├── cart.html
│
├── style.css
│
└── README.md
```

### File Description

| File                | Purpose                                                   |
| ------------------- | --------------------------------------------------------- |
| `index.html`        | Stackline home page and navigation                        |
| `login.html`        | User login form                                           |
| `registration.html` | New user registration form                                |
| `cartlog.html`      | Book catalog                                              |
| `cart.html`         | Shopping cart                                             |
| `style.css`         | Shared styling, animations, layout, and responsive design |
| `README.md`         | Project documentation                                     |

---

## 🕷️ Spider Animation

The project uses an SVG `<symbol>` to define a reusable spider icon.

Instead of creating every spider from scratch, the same SVG symbol is reused with:

```html
<use href="#spider-icon"/>
```

Multiple spiders are positioned around the page and animated using CSS.

The project includes three visual spider variations:

* Normal red spiders
* Dim grey spiders
* Ghost-style low-opacity spiders

There are also hanging spiders attached to animated web threads.

---

## 🎭 CSS Animation

The spiders use CSS keyframe animations such as:

* `crawl`
* `dangle`

The animations create small movements and rotations to make the background feel alive.

The project also respects users who prefer reduced motion through:

```css
@media (prefers-reduced-motion: reduce)
```

This disables the spider animations when the user's system requests reduced motion.

---

## 📱 Responsive Design

The website includes responsive styling for smaller screens.

At widths below `520px`:

* Forms switch to a single-column layout
* Navigation cards become vertically stacked
* Catalog cards expand to fit smaller screens
* Form padding is reduced

This allows the project to remain usable on mobile devices.

---

## 🚀 How to Run

No backend or installation is required.

### 1. Clone the repository

```bash
git clone <your-repository-url>
```

### 2. Open the project folder

```bash
cd Stackline
```

### 3. Open the website

Open:

```text
index.html
```

in any modern web browser.

You can also use **VS Code Live Server** for easier development.

---

## 🔗 Page Navigation

The pages are connected through normal HTML links:

```text
index.html
   │
   ├── login.html
   │
   ├── registration.html
   │
   ├── cartlog.html
   │
   └── cart.html
```

The navigation is entirely front-end based.

---

## ⚠️ Current Limitations

This project is currently a **static front-end prototype**.

It does not yet include:

* Backend authentication
* Database integration
* Real user registration
* Real login validation
* Dynamic cart functionality
* Add-to-cart buttons
* Quantity modification
* Payment processing
* Order management
* Server-side form handling

The forms currently use:

```html
<form action="#" method="post">
```

so submitted data is not actually stored or processed.

---

## 🔮 Future Improvements

Possible future additions include:

* Add JavaScript-based cart functionality
* Add **Add to Cart** buttons
* Store cart data using `localStorage`
* Implement dynamic quantity controls
* Add book search and filtering
* Add more books
* Add book details pages
* Connect forms to a backend
* Add user authentication
* Add MySQL/database support
* Implement checkout and payment flow
* Create an admin dashboard for managing books

---

## 🎯 Learning Objectives

This project demonstrates practical usage of:

* HTML page structure
* Semantic HTML forms
* Tables
* Links and navigation
* Images
* SVG graphics
* CSS variables
* CSS Grid
* CSS Flexbox
* CSS animations
* Responsive design
* Pseudo-elements
* Hover/focus states
* Reusable CSS styling

---

## 👨‍💻 Project

**Stackline — Online Book Store**

A front-end web development project created to practice HTML5 and CSS3 while experimenting with a comic-inspired visual design.

> *"Your friendly neighborhood book dealer."* 🕸️

---
