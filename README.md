<div align="center">
  <img src="./public/favicon.ico" alt="Coffee Shop Logo" width="64" />
  <h1>Coffee Shop — Order & Tip Calculator</h1>
  <p><a href="#english">English</a> | <a href="#español">Español</a></p>
</div>

<p align="center">
  <img src="./docs/screenshots/coffeeshop_1.png" alt="Coffee Shop - Order & Tip Calculator" width="85%" />
</p>

---

<a name="english"></a>

## English

Practice point-of-sale and order management web application for **Coffee Shop**, built with React 19, TypeScript, Tailwind CSS v4, and Vite.

**Live Demo:** [coffeeshop.thepuchadesproject.com](https://coffeeshop.thepuchadesproject.com)

### What the project does

This application simulates a simple coffee shop point-of-sale interface where customers or staff can browse a menu of coffees and pastries, build an order without duplicate line items, select a tip percentage, and calculate the final bill in real time.

* Displays a responsive menu grid of 12 coffee and bakery items with images, descriptions, and prices formatted in EUR (`Intl.NumberFormat`).
* Adds items to the order while incrementing quantities instead of duplicating existing entries.
* Shows the live order summary with individual item prices, quantities, line totals, and a button to remove items.
* Includes a tip percentage selector (`10%`, `20%`, `50%`) that dynamically updates the tip amount and final total.
* Calculates subtotal, tip, and total to pay automatically, with a **Save Order** action that resets the order and tip state.
* Centralizes state transitions (`add-item`, `remove-item`, `add-tip`, `place-order`) using React's `useReducer`.

### Tech Stack

* **Framework & UI:** React 19 (`useReducer` for state management)
* **Language:** TypeScript
* **Styling:** Tailwind CSS v4 (`@tailwindcss/vite`)
* **Build Tool & Dev Server:** Vite
* **Linting:** Oxlint

### Roadmap

- [x] Initial project setup with Vite, React 19, TypeScript, and Tailwind CSS v4
- [x] Responsive menu grid and item cards (`MenuItem`) with static catalog data
- [x] Order state management with `useReducer` (`orderReducer`) and typed actions
- [x] Order summary list (`OrderContents`) with duplicate prevention and item removal
- [x] Tip percentage form (`TipPercentageForm`) with `10%`, `20%`, and `50%` options
- [x] Real-time subtotal, tip, and total calculation (`OrderTotals`) with EUR currency formatting
- [x] Order completion action to clear the cart and reset the selected tip

### Local Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/ThePuchadesProject/coffee-shop.git
   cd coffee-shop
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```
   The application will run locally at `http://localhost:5173` (you can also run `npm run build` to compile for production, `npm run preview` to preview the build, or `npm run lint` to run Oxlint).

---

<a name="español"></a>

## Español

Aplicación web de práctica para gestión de pedidos y cálculo de propinas para **Coffee Shop**, desarrollada con React 19, TypeScript, Tailwind CSS v4 y Vite.

**Demo en vivo:** [coffeeshop.thepuchadesproject.com](https://coffeeshop.thepuchadesproject.com)

### Qué hace el proyecto

Esta aplicación simula un sistema sencillo de punto de venta para una cafetería donde es posible explorar una carta de cafés y repostería, añadir productos a la comanda sin duplicar líneas, seleccionar un porcentaje de propina y calcular el total de la cuenta en tiempo real.

* Muestra una cuadrícula adaptable con 12 productos de cafetería y pastelería, incluyendo imagen, descripción y precio formateado en EUR (`Intl.NumberFormat`).
* Añade productos al pedido incrementando su cantidad en lugar de crear líneas duplicadas.
* Presenta el resumen de la orden con precios unitarios, cantidades, subtotales por producto y botón para eliminar artículos.
* Incluye un selector de propina (`10%`, `20%`, `50%`) que recalcula al instante el importe de la propina y el total final.
* Calcula automáticamente el subtotal, la propina y el total a pagar, con un botón para guardar/finalizar el pedido que reinicia el carrito y la propina.
* Centraliza las transiciones de estado (`add-item`, `remove-item`, `add-tip`, `place-order`) mediante `useReducer` de React.

### Tech Stack

* **Framework e Interfaz:** React 19 (`useReducer` para la gestión del estado)
* **Lenguaje:** TypeScript
* **Estilos:** Tailwind CSS v4 (`@tailwindcss/vite`)
* **Empaquetador y Servidor:** Vite
* **Linter:** Oxlint

### Roadmap

- [x] Configuración inicial del proyecto con Vite, React 19, TypeScript y Tailwind CSS v4
- [x] Diseño adaptable del menú y tarjetas de producto (`MenuItem`) con catálogo estático
- [x] Gestión del estado del pedido con `useReducer` (`orderReducer`) y acciones tipadas
- [x] Resumen del pedido (`OrderContents`) con control de duplicados y eliminación de productos
- [x] Selector de propinas (`TipPercentageForm`) con opciones del `10%`, `20%` y `50%`
- [x] Cálculo dinámico de subtotal, propina y total (`OrderTotals`) con formato de moneda en EUR
- [x] Acción de finalizar pedido para vaciar la comanda y reiniciar la propina

### Instalación local

1. Clona este repositorio:
   ```bash
   git clone https://github.com/ThePuchadesProject/coffee-shop.git
   cd coffee-shop
   ```

2. Instala las dependencias:
   ```bash
   npm install
   ```

3. Inicia el servidor de desarrollo:
   ```bash
   npm run dev
   ```
   La aplicación estará disponible localmente en `http://localhost:5173` (también puedes ejecutar `npm run build` para compilar a producción, `npm run preview` para previsualizar el build o `npm run lint` para ejecutar Oxlint).

---

## Author / Autor

* **The Puchades Project** - [thepuchadesproject.com](https://thepuchadesproject.com)
