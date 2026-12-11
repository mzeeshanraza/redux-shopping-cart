<div align="center">

# 🛒 Redux Shopping Cart

**A React shopping cart with global state managed by Redux Toolkit, products from a live REST API, and a Tailwind CSS UI.**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Redux](https://img.shields.io/badge/Redux_Toolkit-764ABC?style=flat-square&logo=redux&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-CA4245?style=flat-square&logo=reactrouter&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

</div>

## ✨ Features

- **Product listing** fetched from the [Fake Store API](https://fakestoreapi.com)
- **Add to cart / remove from cart** with a Redux Toolkit slice
- **Cart page** with live item count in the navbar
- **Client-side routing** with React Router (`/` and `/cart`)
- **Responsive UI** built with Tailwind CSS

## 🧠 State management

```
src/store
├── store.js       # configureStore()
└── cartSlice.js   # add / remove reducers
```

Components read cart state with `useSelector` and update it with `useDispatch`, so the navbar badge and cart page always stay in sync.

## 🏗️ Project structure

```
src
├── App.jsx
├── components   # Navbar, Products, Create, Read, Edit
├── pages        # Home, Cart
└── store        # Redux store + cart slice
```

## 🚀 Getting started

```bash
git clone https://github.com/mzeeshanraza/redux-shopping-cart.git
cd redux-shopping-cart
npm install
npm run dev
```

---

<div align="center">
Built by <a href="https://github.com/mzeeshanraza">Muhammad Zeeshan Raza</a>
</div>
