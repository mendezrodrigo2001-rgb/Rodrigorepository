# ESTILO PREFERIDO DEL DUEÑO (29/11/2026) — VIGENTE PARA TODO LO NUEVO
Referencia: post "Cuatro looks, una sesión." (portada de carrusel, ~2,5K vistas). Lo que se ve en la pieza:
- **Foto a sangre** (sin marco ni recuadro), pared clara, modelo mirando a cámara o apenas de costado, **ojos abiertos**.
- **Logo Gitana** (script magenta) arriba a la izquierda, chico. (Si no hay archivo del logo, usar "Gitana Jeans" en Gelasio Bold magenta #EA2C85; pedir el logo al dueño.)
- **Kicker** en mayúsculas espaciadas, serif liviana, blanco al ~70 %, justo arriba del titular (ej. "SESIÓN NUEVA").
- **Titular** blanco, **Gelasio Bold** muy grande, 2 líneas, alineado a la izquierda con margen generoso, en oración con punto final ("Cuatro looks, una sesión."), sombra suave.
- **Regla fucsia corta** (≈85 px × 5 px, #EA2C85) debajo del titular y una línea chica en serif blanca ("Deslizá").
- **Degradé oscuro sutil** solo abajo para que el blanco se lea; la foto se ve limpia arriba.
- Poco texto, mucho aire, el producto (jean) completo o a cintura–muslo visible; nunca tapar cara ni jean con el texto.
Regla: es el estilo POR DEFECTO de posts, carruseles, portadas y historias de ahora en más. Excepción vigente: para el beneficio "envío y primer cambio gratis" el dueño pidió versión CLARA (velo crema + texto tinta/fucsia, 29/11); si quiere unificar todo a este estilo, avisar. Reemplaza lo anterior de borde magenta/Playfair cursiva para lo que se cree desde hoy.

# FUENTE VIGENTE (decisión 14/10/2026, reemplaza todo lo anterior sobre tipografía)
**Gelasio Bold** (`fonts/Gelasio-Bold.ttf`, licencia OFL) para TODO: títulos, firma y datos. Sin cursiva. Reemplaza a Playfair Display.
Texto sobre fotos: relleno magenta `#EA2C85` + borde blanco fino (2-3 px sobre 1080 de ancho). Sobre fondo magenta `#EA2C85`: texto crema `#F6EEE3`.
Referencia: post de agosto "Preferimos vender menos y que dure más" (serif gruesa tipo Georgia).

# ACTUALIZACIÓN 14/10/2026 (reemplaza lo que contradiga abajo)
- **Texto sobre fotos:** relleno **magenta `#EA2C85`** con **borde blanco fino** (2 a 3 px sobre 1080 de ancho), sin sombra. Ya no es blanco con borde magenta.
- **Decisión 14/10: la fuente se queda en Playfair Display** (se probó Abril Fatface y se descartó).
- Se mantiene Playfair Display Black Italic (títulos) y Bold Italic (firma y datos), en minúscula normal, alineado derecho, sin texto torcido. Constante `MAGENTA_NUEVO` en `texto_marca.py`.
- Títulos pequeños: no tapar cara ni producto; ubicarlos sobre pared o piso lisos.
- Fondo crema `#F6EEE3` con texto tinta `#2A211C`; piezas de fondo negro con magenta vivo `#F20278` y gris `#CDCDCD`.

# Estilo predeterminado de posts — Gitana Jeans

Aplicar por defecto en todo post, carrusel o portada de Instagram, salvo que se pida otra cosa.
Referencia: post "Hecho para moverse, pensado para durar" (septiembre 2026).

## Tipografía
| Uso | Fuente | Archivo |
|---|---|---|
| Titulares | Playfair Display **Black Italic** | `fonts/PlayfairDisplay-BlackItalic.ttf` |
| Firma "Gitana Jeans", subtítulos, talles/link | Playfair Display **Bold Italic** | `fonts/PlayfairDisplay-BoldItalic.ttf` |

- Texto en minúscula normal (tipo oración), nunca todo en mayúsculas.
- Titulares de 1 a 2 líneas, centrados.

## Colores
| Elemento | Color |
|---|---|
| Relleno del titular | Blanco `#FFFFFF` |
| Borde del titular y de los textos chicos | Magenta `#CC2E85` |
| Línea divisoria | Magenta Gitana `#C41E6A` |
| Relleno de la firma "Gitana Jeans" | Rosa claro `#F6B8D4` (con borde magenta `#CC2E85`) |
| Sombra de todos los textos | Negro al ~60 %, suave (desenfocada) |

## Composición
- Firma: línea magenta corta y, debajo, "Gitana Jeans" en rosa. En carruseles, solo en la última slide.
- El texto nunca tapa caras ni el producto (jean completo, zapatillas incluidas).
- Carrusel 4:5 con fotos verticales: foto completa centrada con esquinas redondeadas y fondo de la misma foto desenfocado; texto arriba.
- Portadas de reels (9:16): todo el texto dentro del centro 3:4 (Instagram recorta ~240 px arriba y abajo en la grilla).

## Datos fijos de la marca
- Tienda: gitanajeans.mitiendanube.com
- Talles: 34 al 44 · envíos a todo el país
- No hablar de cuerpos; sin hashtags salvo pedido; testimonios solo reales.

## Script
`texto_marca.py` aplica este estilo automáticamente:
```bash
python3 gitana-marca/texto_marca.py foto.jpg "POV: saliste de Gitana|con tu jean nuevo…" salida.jpg
python3 gitana-marca/texto_marca.py foto.jpg "All you need|is Gitana" salida.jpg --firma --sub "Talles 34 al 44 · gitanajeans.mitiendanube.com"
```
`|` separa líneas. Sale en 2160×2700 (4:5). Requiere Pillow.
