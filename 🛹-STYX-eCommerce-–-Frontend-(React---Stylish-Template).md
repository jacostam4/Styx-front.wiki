# 📘 Descripción general

El frontend de **STYX eCommerce** está construido en **React** utilizando como base la plantilla **[Stylish eCommerce Store Template](https://templatesjungle.gumroad.com/l/stylish-ecommerce-store-template)** de TemplatesJungle.  

El objetivo es adaptar esta plantilla **HTML/CSS/JS** a una **arquitectura modular en React**, conectada con el backend desarrollado en **Spring Boot + PostgreSQL**, para ofrecer una experiencia de compra moderna, rápida y visualmente atractiva.  

El diseño refleja la esencia de **STYX**: una marca de moda urbana y skate con identidad fuerte, estilo minimalista y enfoque en la funcionalidad.

---

## 🎯 Objetivos

- Reutilizar la base visual del template para acelerar el desarrollo del frontend.  
- Convertir los componentes HTML/CSS en componentes **React** reutilizables y responsivos.  
- Conectar todas las vistas con los endpoints **REST** del backend (autenticación, productos, pedidos).  
- Incorporar **autenticación JWT**, control de roles y flujo de compra completo.  
- Mantener un diseño coherente con la **identidad visual** de STYX.  

---

## 🧱 Stack tecnológico

| Tecnología | Uso |
|-------------|-----|
| **React 18+ (Vite)** | Framework SPA y build optimizado |
| **TailwindCSS / Template Styles** | Base visual y diseño responsivo |
| **Axios** | Consumo de API REST del backend |
| **React Router DOM** | Navegación y protección de rutas |
| **Context API / Redux Toolkit** | Estado global (auth, carrito, usuario) |
| **LocalStorage** | Persistencia del token JWT y carrito |
| **Recharts / Chart.js** | Visualizaciones en el dashboard admin |

---

## 🧭 Estructura funcional del proyecto

### 🛍️ Páginas públicas
- **Inicio:** banners, productos destacados y secciones de promoción.  
- **Catálogo:** lista de productos con filtros por categoría, talla y precio.  
- **Detalle de producto:** información completa, imágenes, tallas y botón “Agregar al carrito”.  
- **Carrito:** productos seleccionados, subtotal y acciones de edición.  
- **Checkout:** flujo de pago (dirección, envío, método de pago).  
- **Login / Registro:** autenticación JWT con validaciones.  

### 👤 Páginas autenticadas
- **Perfil de usuario:** datos personales y direcciones.  
- **Historial de pedidos:** listado de compras con estado y detalles.  

### 🧑‍💼 Panel administrativo
- **Dashboard:** métricas de ventas, usuarios e inventario.  
- **Gestión de productos:** CRUD y carga de imágenes.  
- **Gestión de inventario:** control de stock.  
- **Gestión de pedidos:** actualización de estados.  
- **Gestión de usuarios:** control de roles y permisos.  

---

## 🧠 Adaptación de la plantilla

El proceso de integración de la plantilla en React sigue estas fases:

1. **Separar secciones HTML** en componentes reutilizables (`Header`, `Footer`, `ProductCard`, `Hero`, etc.).  
2. **Limpiar y modularizar estilos:** mantener los CSS originales, pero migrar gradualmente a **Tailwind** o **CSS Modules**.  
3. **Agregar interactividad React:** manejo del carrito, filtros, login/logout.  
4. **Conectar API REST:** usar **Axios** para traer productos, usuarios y pedidos.  
5. **Proteger rutas:** implementar `PrivateRoute` y `AdminRoute` para control de acceso.  
6. **Optimizar performance:** aplicar *lazy loading*, *memoización* y *code splitting*.  

---

## 🔒 Seguridad

- Manejo de sesiones con **JWT** almacenado en `LocalStorage`.  
- **Rutas protegidas** y validación de roles en el frontend.  
- Manejo de errores y **expiración de sesión**.  

---