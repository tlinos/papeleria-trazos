# Trazos & Papel — Papelería creativa

Sitio web del Producto Integrador de Aprendizaje (PIA) de Diseño de interfaces web.

## Archivos

| Archivo | Qué contiene |
| --- | --- |
| `index.html` | Inicio con bienvenida y filosofía, galería de productos por categoría, contacto, menú y pie con redes sociales |
| `gracias.html` | Página simulada de "gracias por tu pedido" |
| `css/main.css` | Todos los estilos, organizados por módulos |
| `js/main.js` | Carrito, filtros, validación, modo noche, contador de visitas, toast y botón para subir |

## Cómo se cumple cada punto

**HTML:** página de inicio con bienvenida y filosofía; galería por categorías (cuadernos, escritura, arte y accesorios); sección de contacto; menú de navegación y pie con redes sociales.

**CSS:** tonos tierra, tipografía cursiva (Caveat) y fondo con textura de papel; Grid y Flexbox; adaptación a móvil y tablet con `@media`; animaciones al pasar el mouse por los productos; estilos en `main.css` divididos por módulos.

**JavaScript:** carrito guardado en memoria; filtro por nombre y por categoría; validación del formulario de contacto y del pedido; modo noche; contador de visitas con `localStorage`; toast al agregar un producto.

**UI profesional:** Bootstrap 5 para tarjetas, navbar y el formulario del pedido en un modal; página de "gracias por tu pedido"; botón flotante para regresar arriba; publicación en GitHub Pages.

## Cómo publicarlo en GitHub Pages

1. Crea una cuenta en https://github.com.
2. Clic en **New repository**, ponle de nombre `papeleria-trazos`, márcalo como **Public** y clic en **Create repository**.
3. Clic en **uploading an existing file** y arrastra `index.html`, `gracias.html`, `README.md` y las carpetas `css` y `js`. Luego clic en **Commit changes**.
4. Entra a **Settings → Pages**. En *Branch* elige `main` y la carpeta `/ (root)`, y presiona **Save**.
5. Espera 1 o 2 minutos y recarga. Arriba aparecerá el link: `https://TU-USUARIO.github.io/papeleria-trazos/`
