
# AgroTumbes — MVP Marketplace (estático)

Este es un MVP **funcional sin backend** para demostrar un marketplace de productos agrícolas de Tumbes.

## ¿Qué incluye?
- **Catálogo** con filtros por categoría (`productos.html`).
- **Carrito** persistente en el navegador y **checkout** que genera un **mensaje de WhatsApp** con el pedido para coordinar pago/entrega.
- **Productores** con ficha simple (`productores.html`).
- Plantillas básicas de **Términos** y **Privacidad**.

## Configuración rápida
1. Descomprime la carpeta y abre `index.html` en tu navegador para probar.
2. Edita `js/settings.js` y reemplaza `adminWhatsApp` por el número real (formato internacional, ej. `+51987654321`).
3. Edita `data/products.json` y `data/producers.json` para ajustar productos y productores.

## Despliegue en 2 minutos (Netlify / Vercel)
- **Netlify**: Arrastra y suelta la carpeta en https://app.netlify.com/drop (elige `index.html` como entrada).
- **Vercel**: Crea un proyecto "Static" y sube esta carpeta.
- **GitHub Pages**: Sube la carpeta a un repo y habilita Pages en la rama default.

## Pasarela de pago (Culqi / Izipay) — Próximo paso
Este MVP **no procesa tarjetas** directamente (es deliberado para simplificar). Hay dos formas de integrar pagos reales:

1) **Links de pago**: Crea links/QR en Culqi/Izipay y pégalos en el mensaje de WhatsApp o envíalos al cliente tras el pedido.
2) **Plugin WooCommerce** (si migras a WordPress): Instala WooCommerce y el plugin oficial de Culqi/Izipay. Mantén este diseño como referencia UI.

## Logística
Este MVP usa WhatsApp para acordar entrega. Para la versión 1.0:
- Define zonas de reparto y tarifas.
- Ofrece `Retiro en punto` (ej. sábado 10:00 en la plaza de Tumbes).
- Integra una calculadora de envío básica (lista plana por distrito).

## Estructura
- `/data/*.json`: productos y productores.
- `/assets/*.png`: imágenes de muestra.
- `/js/*.js`: lógica (carrito, utilidades).
- `/css/styles.css`: estilos.

## Notas para el concurso Crea y Emprende
- Guarda **fotos fechadas** de entrevistas, talleres e iteraciones del prototipo.
- Realiza un **piloto** con 1-2 ventas reales y documenta el antes/después (precio y margen del productor).
- Agrega en `index.html` un video corto (30–60s) mostrando el flujo del pedido.

¡Éxitos! 🚀
