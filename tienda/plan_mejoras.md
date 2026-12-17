# Plan de mejoras Gitana Jeans (auditoría Peakk Media + notas de Keep)

Método para gastar pocos tokens: un lote = leer los archivos del tema una vez (a disco, parchear con python), un solo
update_theme_files, un script de Playwright que verifica varias páginas, y una sola maqueta combinada cuando el cambio
es visual. Siempre en el borrador (list_themes primero). No se re-explora lo ya hecho.

## Lote A - Ficha y carrito (armado, falta OK final)
- Sección nueva en la ficha (tarjetas, pestañas Diseño/Talles/Calidad/Cambios, "Cómo llevarlo" con fotos). Calce según modelo.
- Carrusel "Completalo con": flechas, arrastre con mouse, botón Agregar, tarjetas más chicas.
- Ocultar SKU, unificar el recorrido (breadcrumb), más aire antes de productos similares, aire entre texto y botón del carrito.
- Pendiente de tu lado: captura del "bloque que se ve raro" en la ficha.

## Lote B - Tarjetas de producto (solo CSS/JS en footer.json, afecta home, categorías y sliders)
- Nombre en negrita, más grande y con la tipografía de la ficha; mayúsculas unificadas.
- Sacar la etiqueta "Envío gratis". Botón Comprar del mismo color en todos. "contado" -> "precio de lista".
- Orden de precios: lista, cuotas, transferencia. Hover en botones y enlaces.

## Lote C - Home
- Banner principal con título, descripción y botón. Cinta superior que corre continua.
- "Elegí tu modelo": flechas, 5 categorías principales. Intercalar banner y grilla.
- "Para vos / Para ella": títulos nuevos, solo nombre del producto, mismo texto en los dos botones. Cambiar el banner.
- "¿Dudás con el talle?" como mini banner con botón a WhatsApp (target blank). "Elegimos con vos" linkeado.
- Tarjeta sin cargo con botón. Reseñas del mismo alto con nombre real. Títulos de sección con un solo estilo.
- Beneficios en menos lugares (cinta + una sola barra).

## Lote D - Guía de talles
- Pasar la imagen a HTML (tabla de medidas), un solo título centrado, dos columnas, botón a WhatsApp.
- Popup de medidas: sacar "otras marcas". Sumar cintura y cadera para elegir el talle.

## Lote E - Menú, footer y páginas (parte depende del panel)
- Menú: Partes de arriba / Partes de abajo, Guía de talles y Contacto, Remeras sin subcategoría, revisar Babucha.
- Footer: fondo beige, logo, 4 columnas (Menú, Ayuda, Contacto), redes y locales.
- Páginas Contacto, Preguntas frecuentes (reemplaza política), Políticas de privacidad: las creás vos vacías en el panel
  y yo las completo desde el tema. Filtro de color en cajitas (script como el de talles).

## Solo tuyo (panel o fuera de la tienda)
- Dominio propio .com.ar (NIC Argentina + conectar en Tiendanube). Logo del checkout (Configuración > Checkout).
- Fotos para Quiénes somos. Texto de la política en el panel. Epígrafes de Instagram.

## Keep (capturas del usuario)
Nombres de productos más grandes (B), botones comprar mismo color (B), categorías del home con flecha (C),
Para vos/Para ella + banner (C), sacar "otras marcas" del popup de la guía (D), cintura y cadera en la guía (D),
video y mejorar la ficha (A).
