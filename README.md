# landing-page-libro

Landing page moderna y ligera (sin frameworks), ideal para **promocionar un libro / eBook / autor** con enfoque en conversión (captación, ventas o contacto).

## 🚀 Demo
👉 https://tudemo.com

## 🧩 Características
- Diseño **responsive** con layout limpio y legible.
- Header con **menú móvil** y comportamiento **sticky** al hacer scroll.
- Secciones listas para conversión:
  - Hero (con botón “play” estilo CTA)
  - Benefits (grid de beneficios)
  - Chapters (capítulos/temario)
  - Preview (vista previa por **tabs**)
  - Pricing (planes con “bundle” destacado)
  - Author (presentación del autor)
  - Achievements (premios/logros)
  - Contact (formulario + datos de contacto)
  - Footer completo

> Estructura y secciones en el HTML. :contentReference[oaicite:2]{index=2}

## 🛠️ Tecnologías usadas
- **HTML5**
- **CSS3**
  - Variables CSS (design tokens)
  - Flexbox + Grid
  - Media queries (breakpoints)
  - Animaciones y transiciones CSS
- **JavaScript (Vanilla)**
  - Toggle del menú (mobile)
  - Header sticky al scroll
  - Tabs para “Chapter Preview”
- **Google Fonts** (Philosopher + Poppins)
- **Ionicons** (íconos)

> Fuentes e íconos referenciados en el HTML. :contentReference[oaicite:3]{index=3}  
> Estilos, tokens, responsive y animaciones en CSS. :contentReference[oaicite:4]{index=4}  
> Lógica de navbar/header/tabs en JS. :contentReference[oaicite:5]{index=5}  
> Guía rápida de estilos (tokens). :contentReference[oaicite:6]{index=6}

## 🎨 Tipo de diseño
- Estilo **editorial/minimalista**, enfocado en lectura y jerarquía tipográfica.
- Paleta suave (rosados/violetas) con estética “premium” para libro/autor.
- Cards y secciones listas para personalizar a la marca.

## ✨ Animaciones e interacciones
- Header sticky con animación de entrada (slide-in).
- Botón “play” con animación tipo pulso.
- Cards con hover/transform (benefits, chapters, pricing, achievements).
- Preview con tabs: cambia el capítulo activo y muestra la imagen correspondiente.

> Animaciones `slideIn` y `pulse` + hovers en CSS. :contentReference[oaicite:7]{index=7}  
> Comportamiento de tabs en JS. :contentReference[oaicite:8]{index=8}

## 📂 Estructura del proyecto
- `index.html` → estructura y secciones
- `style.css` → estilos globales, componentes y responsive
- `script.js` → interacciones (menú, sticky header, tabs)
- `style-guide.md` → guía de estilos (colores, tipografías, tokens)

## ⚙️ Cómo usar
1. Cloná el repositorio:
   ```bash
   git clone <tu-repo>
2. Abrí index.html en el navegador (o usá Live Server en VSCode).
3. Personalizá textos, imágenes, enlaces y datos del autor/libro.

Personalización rápida

Branding: editá variables en :root dentro de style.css.

Contenido: cambiá textos e imágenes en index.html.

Secciones: eliminá o duplicá bloques según necesidad.

CTA: configurá botones “BUY NOW” y links a WhatsApp / checkout / formulario.

⚠️ Importante (alcance)

Este proyecto es front-end estático:

El formulario de contacto necesita backend o servicio externo (Formspree, Google Forms, etc.).

Los botones “BUY NOW” son UI y requieren integración (checkout/pago/link a tienda).

📌 Uso recomendado

Ideal para:

Lanzamiento de libro / eBook

Página de autor / escritor

Venta de infoproducto (curso, guía, manual)

Landing para campaña de anuncios (Meta/Google) con 1 CTA principal

💰 Estimativo de costo de ventas (cerrar + entregar “todo incluido”)

Estimación práctica de tiempo/costo para vender + adaptar + publicar (no es el precio final).

1) Preventa

Mensajes + reunión + propuesta + ajustes: 2 a 6 horas

2) Producción (adaptación al cliente)

Branding (colores, tipografía, logo): 2 a 5 horas

Carga de contenido real (texto + imágenes): 3 a 10 horas

Ajustes responsive + revisión final: 2 a 4 horas

3) Operativo (dominio/hosting/deploy)

Configuración hosting + SSL + deploy: 1 a 3 horas

Costos externos: dominio + hosting (según proveedor/plan)

✅ Total típico: 10 a 28 horas

Regla rápida:
costo_estimado ≈ horas_totales × tu_tarifa_hora + (dominio/hosting)

🧾 Créditos / Base del template

Este proyecto parte de una base de plantilla pública (se observan avisos “copyright 2022 codewithsadee”) y fue adaptado para uso/personalización.
Si vas a redistribuir o revender como plantilla, revisá la licencia y mantené los avisos/créditos correspondientes.

Avisos visibles en HTML/CSS. 


📄 Estado

✔ Listo para producción (modo estático)
✔ Adaptable a branding del cliente