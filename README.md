# Google Store Replica — HTML/CSS/JS + PHP + MySQL/MariaDB

Tu mismo diseño (el HTML que enviaste), sin ningún cambio visual, ahora convertido
en `index.php` con carrito de compras real conectado a base de datos.

## Estructura

```
store2/
├── index.php            → EXACTAMENTE tu mismo diseño/HTML, ahora en PHP
├── css/style.css         → tu mismo CSS (extraído tal cual) + estilos nuevos
│                            del carrito/botón MySQL al final del archivo
├── js/main.js            → tu mismo JavaScript original (scroll + carrusel)
│                            + funciones nuevas del carrito al final
├── php/
│   ├── config.php         → conexión PDO a MariaDB/MySQL
│   ├── api_cart_add.php   → POST: agrega producto al carrito (por sku)
│   ├── api_cart_get.php   → GET: contenido del carrito
│   ├── api_cart_remove.php→ POST: quita un producto del carrito
│   ├── api_checkout.php   → POST: compra SIN requerir login
│   └── db_view.php        → página del botón "MySQL": imprime toda la BD
└── sql/schema.sql        → crea la base y llena el catálogo inicial
```

## Qué se agregó (sin tocar tu diseño)

1. **`index.php`**: es tu mismo archivo. Solo se hicieron 4 cambios mínimos y
   necesarios para que la funcionalidad prenda:
   - El `<style>` se movió a `css/style.css` (mismo contenido, cero cambios).
   - El `<script>` se movió a `js/main.js` (mismo contenido, cero cambios).
   - Los 4 enlaces "Buy ›" (Home Speaker, Nest Cam Outdoor, Nest Cam Indoor,
     Nest Doorbell) ahora tienen `data-sku`, `data-name` y `data-price` para
     poder agregarlos al carrito.
   - El botón del carrito tiene `id="cartBtn"` + un contador (badge), y se
     agregó un botón nuevo **"MySQL"** al lado, que abre `php/db_view.php`.
   - Al final del `<body>` se agregó el panel lateral del carrito (oculto por
     defecto, no afecta el diseño visible).

2. **Carrito sin login**: al hacer clic en "Buy", el producto se guarda en la
   tabla `cart` ligado a un `session_token` de tu sesión de PHP (no a un
   usuario). El botón "Comprar ahora" del carrito llama a
   `php/api_checkout.php`, que mueve todo a `purchases`/`purchase_items` —
   **no pide iniciar sesión en ningún momento**.

3. **Botón "MySQL"**: en el header, junto al carrito. Abre `php/db_view.php`
   en una pestaña nueva y **imprime el contenido completo de la base de
   datos** (tablas `products`, `cart`, `purchases`, `purchase_items`),
   leyendo directamente con `SELECT * FROM tabla` vía PDO.

## Instalación

1. Copia la carpeta `store2/` a `htdocs` (XAMPP) o `www` (WAMP/MAMP).
2. En phpMyAdmin, pestaña **SQL**, ejecuta el contenido de `sql/schema.sql`.
   Esto crea `google_store_replica` con las tablas y el catálogo inicial.
3. Revisa `php/config.php` si tu MySQL no usa `root` sin contraseña.
4. Abre `http://localhost/store2/index.php`.
5. Da clic en "Buy" en cualquier producto del carrusel "Popular on the
   Google Store", abre el carrito (ícono 🛒) y da "Comprar ahora".
6. Da clic en el botón **MySQL** del header para ver los registros impresos
   directo desde la base de datos.
