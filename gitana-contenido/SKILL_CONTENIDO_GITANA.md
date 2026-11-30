---
name: gitana-contenido
description: Crear contenido de Instagram (historias, reels, carruseles, posts, clips) para Gitana Jeans, marca argentina de jeans femeninos (tienda Tienda Nube, Mar del Plata). Usar siempre que se pida contenido, copy, historias, reels, posts, portadas o clips de la marca.
---

# Gitana Jeans — Skill de contenido

## 1. Marca y tono
- Marca argentina de jeans para mujer. Look **premium, natural, "cara y fina"**. Nunca estridente, nunca "muy IA", nunca forzado.
- Español argentino: **voseo**, femenino ("ármate", "elegí", "descubrí"). Cálido, cercano, elegante. Pocos emojis.
- **El jean es el protagonista**: la foto debe dejar ver el jean (calce, lavado, detalles). Ojos abiertos en las fotos.
- Menos venta, más contenido limpio: equilibrar piezas de oferta con piezas sin texto de venta.

## 2. Reglas legales y de oferta
- Las promos se llaman **"BLACK GITANA"** (nunca "Black Friday"). La del Cyber: "CYBER GITANA" (confirmar con el dueño).
- Oferta Cyber vigente: **solo "20% OFF con transferencia"**. No inventar otras (ni cuotas ni envío por monto salvo que el dueño las confirme).
- Beneficios permanentes (todas las compras, todo el país):
  - **Envío gratis**.
  - **Primer cambio gratis en cada compra**: 30 días, prenda sin uso y con la etiqueta puesta.
  - **Asesoramiento personalizado por WhatsApp**.
- Nunca publicar en Instagram, gastar en anuncios ni borrar definitivamente sin que el dueño lo pida.

## 3. Rutina diaria
Cada día: **2 historias + 1 historia testimonio + 1 pieza de feed** (post o carrusel) con su **copy en Word (.docx)**.
- No repetir prendas ni fotos entre feed e historias del mismo día.
- Usar todo el material de Drive (no siempre las mismas fotos).
- Cada historia tiene un **objetivo claro** (teaser, emoción, beneficio, prueba social, llamado a la tienda).
- Secuencias: teaser/misterio → emocional → beneficio → cierre con link.

## 4. Formato y zonas seguras (historias/reels, 1080×1920)
- **Prohibido texto en los 250 px de arriba y los 340 px de abajo.**
- Dejar libre la caja del sticker de link: aprox. x 60–1020, y 1390–1570.
- Todo texto dentro de y 250–1380.
- Feed: 4:5 (1080×1350) o cuadrado.

## 5. Estilo visual por defecto
- **Foto a pantalla completa + titular grande en blanco (Gelasio Bold)**, logo arriba a la izquierda, kicker en mayúsculas con letterspacing, línea fucsia fina, degradé sutil. Referencia: post "Cuatro looks, una sesión."
- Paleta: fucsia `#EA2C85`, fucsia apagado `#A3265F`, crema `#F6EEE3`, tinta `#2A211C`, rosa de portada (255,224,240).
- Fuentes: Gelasio Bold (titulares), Playfair Display Black Italic (estilo marca de posts), Inter Light (apoyos).
- **Piezas de beneficios/Cyber en CLARO**: velo crema suave, texto tinta + fucsia, nada oscuro.
- Siempre: "Gitana Jeans" como firma discreta.

## 6. Técnica (todo local, sin generar video con IA)
Herramientas: Python (Pillow, numpy, OpenCV, python-docx), ffmpeg, Google Drive (subir/ordenar).
- **Video real en cámara lenta**:
  `ffmpeg -i in.mov -vf "scale=1080:1920:force_original_aspect_ratio=increase:flags=lanczos,crop=1080:1920,fps=30,setpts=PTS*2.0,minterpolate=fps=30:mi_mode=mci:mc_mode=aobmc:vsbmc=1,eq=contrast=1.05:saturation=1.06:brightness=0.02,unsharp=5:5:0.5:5:5:0.0,fade=t=in:st=0:d=0.3,fade=t=out:st=5.0:d=0.4,format=yuv420p" -an -c:v libx264 -preset medium -crf 21 -movflags +faststart out.mp4`
- **Foto animada (zoom lento)**:
  `ffmpeg -loop 1 -t 6.3 -i foto.jpg -vf "fps=30,scale=1404:2496:flags=lanczos,setsar=1,zoompan=z='1.0+0.42*on/180':x='iw/2-(iw/zoom/2)':y='(ih-ih/zoom)*(0.30+0.28*on/180)':d=1:s=1080x1920:fps=30,eq=contrast=1.04:saturation=1.05:brightness=0.02,fade=t=in:st=0:d=0.3,fade=t=out:st=5.9:d=0.4,format=yuv420p" -an -c:v libx264 -crf 21 -movflags +faststart out.mp4`
- **Reels**: planos de 1.8–2.4 s a mitad de velocidad, unidos con `xfade=transition=fadeblack` de 0.8 s. El texto NO va durante las transiciones.
- **Textos sobre foto**: velo/degradé detrás, nunca encima del cuerpo ni la prenda; si la pared es clara, texto en tinta.
- **Recorte 4:5**: calcular el crop sobre la foto completa (no sobre una pre-recortada).
- Drive: el conector limita la subida (~3 MB): subir versión liviana 540p (`scale=540:960`, `crf 27`) y entregar la completa por chat.

## 7. Entregables
1. Imágenes/videos listos (1080×1920 historias, 4:5 feed).
2. Copy del feed en .docx (título, caption, hashtags, CTA).
3. Subir a la carpeta de Drive del día y dejar nota en el PLAYBOOK del proyecto.

## 8. Qué no hacer
- Fondos oscuros en beneficios/Cyber, estética "muy IA", exceso de efectos.
- Decir "Black Friday". Inventar descuentos o condiciones.
- Texto en zonas prohibidas o tapando el sticker de link.
- Repetir la misma foto o prenda el mismo día.
