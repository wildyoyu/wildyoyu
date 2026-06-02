# Wildyoyu v2 — Diseño y especificación

**Fecha:** 2026-06-02  
**Stack:** Astro 5 + Netlify (sin cambios de infraestructura)  
**Carpeta:** `C:\Users\jorge\Desktop\wildyoyu-v2`

---

## Objetivo

Rediseño visual completo de wildyoyu.com manteniendo la estructura de páginas y contenido existente. El objetivo es un look premium estilo Apple — dark, refinado, animaciones de scroll suaves, microinteracciones en hover — con el color de marca rojo `#ff0015` como acento principal.

---

## Tokens de diseño

```css
--bg0:    #080808;   /* fondo base */
--bg1:    #111111;   /* superficies */
--bg2:    #181818;   /* superficies elevadas */
--fg:     #f0f0f0;   /* texto principal */
--muted:  #888888;   /* texto secundario */
--accent: #ff0015;   /* rojo marca */
--accent-glow: color-mix(in oklab, #ff0015 35%, transparent); /* halo */
--stroke: color-mix(in oklab, #ff0015 18%, transparent);      /* bordes sutiles */
--radius: 16px;
--radius-sm: 10px;
--nav-h:  64px;
```

**Fuentes:** Inter Variable (UI/cuerpo) + Newsreader Variable (títulos serif). Sin cambios.

---

## Estructura de páginas (sin cambios funcionales)

| Ruta | Componente principal |
|------|---------------------|
| `/` | Hero + SectionLanding + CalendarMini |
| `/gallery` | Grid filtrable por categoría |
| `/wallpapers` | Grid descargable |
| `/calendar` | Tabla de eventos astronómicos + drops |
| `/equipo` | Scroll narrativo con equipo fotográfico |
| `/contact` | Formulario |

---

## NavBar

- Logo SVG a la izquierda (no texto)
- Links: Explorar (dropdown), **Tienda** (botón rojo primario → `wildyoyu.com/tienda/`), Contacto
- Sticky con `backdrop-filter: blur(14px)` y fondo `rgba(8,8,8,0.88)`
- Al scroll >50px: aparece borde inferior `1px solid var(--accent)` con transición suave
- Mobile: hamburger menu con slide-in lateral

---

## Hero (index)

- Foto de perfil circular, más grande, con **anillo rojo animado** (glow pulsante)
- Nombre "wildyoyu" en Newsreader 900, grande
- Tagline: "Macro · Wildlife · Night sky"
- Botones CTA: "Ver galería" (outline) + "Tienda" (rojo sólido)
- Iconos RRSS (Instagram, TikTok) con hover lift

---

## SectionLanding (3 tarjetas de categoría)

- Cards con fondo oscuro + imagen de preview al hover (ya existe)
- Nuevo: al hover, la tarjeta se eleva `translateY(-8px)` + sombra roja difusa
- Texto del título con glow rojo en hover
- Transición `cubic-bezier(0.25, 0.46, 0.45, 0.94)` — curva Apple

---

## Galería

- Grid responsive (3 col mobile → 5 col desktop)
- Hover: zoom suave (scale 1.06) + overlay oscuro + nombre centrado
- Lightbox al click (ya existe, mantener)
- Filtros por categoría como tabs con estilo actualizado

---

## Wallpapers

- Igual que galería
- En hover aparece botón "Descargar" con icono, sobre overlay rojo semitransparente

---

## Calendario

- Tabla limpia, filas alternas con fondo sutil
- Punto rojo `●` para eventos de drops/lanzamientos
- Punto blanco para eventos astronómicos
- Cabecera del mes con Newsreader

---

## Equipo (página `/equipo`)

- Scroll narrativo: cada pieza de equipo ocupa el viewport completo
- Sticky: la imagen/video del equipo se queda fija mientras el texto scrollea a la derecha
- Animación de entrada: fade + slide desde derecha
- Vídeos autoplay muted loop al entrar en viewport

---

## Footer

- Logo pequeño + copyright
- Links: Galería · Contacto · Mi equipo · Instagram · TikTok
- Línea superior con gradiente `transparent → #ff0015 → transparent`

---

## Animaciones (estilo Apple)

Todas las animaciones siguen estos principios:
- Duración: 0.3s–0.6s
- Easing: `cubic-bezier(0.25, 0.46, 0.45, 0.94)` o `ease-out`
- Scroll reveal: `IntersectionObserver` con `opacity 0→1` + `translateY(30px→0)`
- Hover lifts: `translateY(-4px)` a `-8px` según importancia del elemento
- Sin animaciones si `prefers-reduced-motion: reduce`

---

## Botón Tienda

- Presente en NavBar (rojo sólido, siempre visible)
- Presente en Hero como CTA secundario
- URL: `https://wildyoyu.com/tienda/`
- `target="_blank" rel="noopener"` — abre en nueva pestaña

---

## Contenido de muestra (para la v2 inicial)

- 4-5 fotos por categoría en `/gallery`
- 4-5 wallpapers en `/wallpapers`
- El resto se añadirá en futuras iteraciones

---

## Despliegue

Igual que la versión anterior:
1. `npm run build`
2. `git add -A`
3. `git commit -m "deploy: wildyoyu v2"`
4. `git push -u origin main`

Netlify detecta el push y publica automáticamente.

---

## Estructura de archivos nueva carpeta

```
wildyoyu-v2/
├── src/
│   ├── components/
│   ├── content/
│   ├── data/
│   ├── layouts/
│   ├── pages/
│   └── styles/
├── public/
│   ├── logo.svg
│   ├── logo.png
│   ├── photos/
│   └── wallpapers/
├── docs/superpowers/specs/
├── astro.config.mjs
├── package.json
└── netlify.toml
```
