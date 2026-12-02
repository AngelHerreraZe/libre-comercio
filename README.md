# 🛒 Libre Comercio — E-commerce en React

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white) ![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-764ABC?logo=redux&logoColor=white) ![Bootstrap](https://img.shields.io/badge/React_Bootstrap-7952B3?logo=bootstrap&logoColor=white)

Tienda en línea completa que consume una API REST de e-commerce: catálogo, filtros, detalle de producto, carrito y compras. Proyecto del bootcamp de Academlo.

## ✨ Características

- **Catálogo** con búsqueda y filtro por categorías.
- **Detalle de producto** con productos relacionados.
- **Carrito lateral**: agregar, aumentar/disminuir cantidades y eliminar.
- **Login** con token y **rutas protegidas**.
- **Historial de compras**.
- Estado global con **Redux Toolkit** (slices por dominio y *thunks* para las peticiones).
- Formularios con **React Hook Form**.
- Pantalla de carga global.
- Diseño **responsivo** con React Bootstrap + Bootswatch.

## 🛠️ Stack

React · Vite · Redux Toolkit · React Router · React Bootstrap · Axios · React Hook Form

## 🗂️ Estructura

```text
src/
├── pages/        Home, Login, ProductDetail, Purchases
├── components/   NavBar, AsideBar, CartSidebar, LoadingScreen, ProtectedRoutes
├── store/slices/ cart, products, purchases, relatedProducts, singleProduct, isLoading
└── utils/        configuración de headers con el token
```

## 🚀 Cómo ejecutarlo

```bash
npm install
npm run dev      # servidor de desarrollo
npm run build    # build de producción
```

> API consumida: `e-commerce-api-v2.academlo.tech`

---

## 👤 Autor

**Angel Herrera Zermeño** — Desarrollador de software
[GitHub @AngelHerreraZe](https://github.com/AngelHerreraZe)
