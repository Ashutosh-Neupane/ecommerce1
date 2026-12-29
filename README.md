# ShopSphere

A responsive landing page for an imaginary shop. The products are sample content; there is no cart or backend.

## Features

- Header, hero section and product cards
- Responsive layout with Tailwind CSS

## Stack

React 19, Vite, Tailwind CSS 4

## Run it locally

You need Node.js 24 (see `.nvmrc`).

```bash
git clone https://github.com/Ashutosh-Neupane/ecommerce1.git
cd ecommerce1
npm install
npm run dev
```

Open <http://localhost:5173>.

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Build for production into `dist/` |
| `npm run preview` | Serve the production build |
| `npm run lint` | Run ESLint |

## Structure

```
src/
├── App.jsx
├── components/Home.jsx     The landing page
└── shared/Header.jsx       Site header
```
