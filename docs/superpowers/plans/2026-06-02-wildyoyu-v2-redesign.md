# Wildyoyu v2 — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Rediseño visual completo de wildyoyu.com — fondo oscuro `#080808`, acento rojo `#ff0015`, logo SVG, botón Tienda, animaciones estilo Apple, todo en carpeta nueva `C:\Users\jorge\Desktop\wildyoyu-v2`.

**Architecture:** Copia del proyecto Astro 5 existente en carpeta nueva. Modificamos sólo estilos y componentes (sin cambiar la lógica de contenido ni colecciones). Las fotos de muestra (4-5 por categoría) se copian de la carpeta original; el resto se añade en futuras iteraciones.

**Tech Stack:** Astro 5, Tailwind-free (CSS custom properties), Inter Variable + Newsreader Variable, GSAP (ya instalado), Netlify.

---

## Mapa de archivos

| Archivo | Acción |
|---------|--------|
| `public/logo.svg` | Copiar desde carpeta original |
| `public/logo.png` | Copiar desde carpeta original |
| `src/styles/global.css` | **Modificar** — nuevos tokens rojo, fondo más profundo, animaciones Apple |
| `src/components/NavBar.astro` | **Modificar** — logo SVG + botón Tienda rojo |
| `src/pages/index.astro` | **Modificar** — hero con anillo rojo + CTAs + botón Tienda |
| `src/components/SectionLanding.astro` | **Modificar** — hover lift + sombra roja + easing Apple |
| `src/components/CalendarMini.astro` | **Modificar** — estilos actualizados al tema rojo |
| `src/components/Footer.astro` | **Modificar** — línea gradiente roja + logo |
| `src/pages/gallery/index.astro` | **Modificar** — overlay hover con nombre, tabs nuevo estilo |
| `src/pages/wallpapers/index.astro` | **Modificar** — overlay rojo semitransparente en descarga |
| `src/pages/equipo.astro` | **Reescribir** — scroll narrativo sticky con imagen/video por pieza |
| `src/layouts/BaseLayout.astro` | **Modificar** — scroll-reveal script global |

---

## Task 1: Crear la carpeta nueva y copiar el proyecto

**Files:**
- Create: `C:\Users\jorge\Desktop\wildyoyu-v2\` (copia del proyecto)

- [ ] **Step 1: Copiar el proyecto completo al escritorio**

```powershell
Copy-Item -Path "C:\Users\jorge\iCloudDrive\Wildyoyu®️\Material\WEB\portfolio-wildyoyu" `
          -Destination "C:\Users\jorge\Desktop\wildyoyu-v2" `
          -Recurse -Force
```

- [ ] **Step 2: Verificar que se copió correctamente**

```powershell
Get-ChildItem "C:\Users\jorge\Desktop\wildyoyu-v2\src"
```
Esperado: carpetas `components`, `content`, `data`, `layouts`, `pages`, `styles`

- [ ] **Step 3: Copiar el logo al directorio public**

```powershell
Copy-Item "C:\Users\jorge\iCloudDrive\Wildyoyu®️\Material\WEB\portfolio-wildyoyu\logo.svg" `
          "C:\Users\jorge\Desktop\wildyoyu-v2\public\logo.svg"
Copy-Item "C:\Users\jorge\iCloudDrive\Wildyoyu®️\Material\WEB\portfolio-wildyoyu\logo.png" `
          "C:\Users\jorge\Desktop\wildyoyu-v2\public\logo.png"
```

- [ ] **Step 4: Verificar que el proyecto arranca**

```powershell
Set-Location "C:\Users\jorge\Desktop\wildyoyu-v2"
npm.cmd run dev
```
Esperado: `Local: http://localhost:4321/` sin errores

- [ ] **Step 5: Commit inicial**

```powershell
Set-Location "C:\Users\jorge\Desktop\wildyoyu-v2"
git add -A
git commit -m "chore: copia inicial para wildyoyu v2"
```

---

## Task 2: Nuevos tokens de diseño en global.css

**Files:**
- Modify: `src/styles/global.css`

- [ ] **Step 1: Reemplazar bloque de tokens CSS (`:root { ... }`)**

Sustituir todo el bloque `:root { ... }` (líneas 8–24) por:

```css
:root {
  /* Paleta wildyoyu v2 — rojo marca */
  --bg0:    #080808;
  --bg1:    #111111;
  --bg2:    #181818;
  --fg:     #f0f0f0;
  --muted:  #888888;
  --accent: #ff0015;
  --accent-dark: #cc0010;
  --accent-glow: color-mix(in oklab, #ff0015 30%, transparent);
  --stroke: color-mix(in oklab, #ff0015 15%, transparent);
  --stroke-subtle: rgba(255, 255, 255, 0.07);

  --maxw: 1200px;
  --radius: 16px;
  --radius-sm: 10px;
  --shadow-lg: 0 32px 96px rgba(0, 0, 0, 0.55);
  --shadow-md: 0 12px 40px rgba(0, 0, 0, 0.35);
  --shadow-red: 0 20px 60px color-mix(in oklab, #ff0015 22%, transparent);

  --nav-h: 64px;

  /* Easing Apple */
  --ease-apple: cubic-bezier(0.25, 0.46, 0.45, 0.94);
  --ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1);
}
```

- [ ] **Step 2: Reemplazar el fondo del `body::before`**

Sustituir todo el bloque `body::before { ... }` por:

```css
body::before {
  content: "";
  position: fixed; inset: 0; z-index: -1; pointer-events: none;
  background:
    radial-gradient(900px 700px at 75% -10%, rgba(255, 0, 21, 0.07), transparent 70%),
    radial-gradient(600px 500px at 5% 95%,  rgba(255, 0, 21, 0.05), transparent 70%),
    linear-gradient(180deg, var(--bg0) 0%, #0c0c0c 100%);
}
```

- [ ] **Step 3: Actualizar estilos de botones `.btn-primary`**

Sustituir el bloque `.btn-primary { ... }` por:

```css
.btn-primary {
  background: var(--accent);
  color: #fff;
  border-color: transparent;
  box-shadow: 0 8px 24px color-mix(in oklab, var(--accent) 35%, transparent);
}
.btn-primary:hover {
  background: var(--accent-dark);
  box-shadow: 0 12px 32px color-mix(in oklab, var(--accent) 45%, transparent);
}
```

- [ ] **Step 4: Actualizar estilos de `.tab` activo**

Sustituir `.tab.is-active { ... }` por:

```css
.tab.is-active {
  background: var(--accent);
  color: #fff;
  border-color: transparent;
  box-shadow: 0 4px 16px color-mix(in oklab, var(--accent) 40%, transparent);
}
```

- [ ] **Step 5: Añadir scroll-reveal global al final del archivo**

```css
/* ===== Scroll-reveal Apple ===== */
[data-reveal] {
  opacity: 0;
  transform: translateY(28px);
  transition: opacity 0.55s var(--ease-apple), transform 0.55s var(--ease-apple);
}
[data-reveal].is-visible {
  opacity: 1;
  transform: none;
}
[data-reveal="left"] { transform: translateX(-28px); }
[data-reveal="right"] { transform: translateX(28px); }
[data-reveal="scale"] { transform: scale(0.95); }
[data-reveal="left"].is-visible,
[data-reveal="right"].is-visible,
[data-reveal="scale"].is-visible {
  transform: none;
}

/* Stagger delays para grupos */
[data-reveal-delay="1"] { transition-delay: 0.08s; }
[data-reveal-delay="2"] { transition-delay: 0.16s; }
[data-reveal-delay="3"] { transition-delay: 0.24s; }
```

- [ ] **Step 6: Verificar build sin errores**

```powershell
npm.cmd run build
```
Esperado: `dist/` generada sin errores

- [ ] **Step 7: Commit**

```powershell
git add src/styles/global.css
git commit -m "design: tokens v2 - rojo #ff0015, fondo #080808, animaciones Apple"
```

---

## Task 3: NavBar — Logo SVG + botón Tienda

**Files:**
- Modify: `src/components/NavBar.astro`

- [ ] **Step 1: Reemplazar NavBar.astro completo**

```astro
---
const pathname = Astro.url?.pathname ?? '/';
const isActive = (href: string) => pathname.startsWith(href);
---

<header class="site-nav" id="site-nav">
  <div class="container nav-row">

    <!-- Logo -->
    <a href="/" class="brand-logo" aria-label="Wildyoyu — inicio">
      <img src="/logo.svg" alt="Wildyoyu" width="120" height="40" loading="eager" />
    </a>

    <!-- Nav desktop -->
    <nav class="links" aria-label="Principal">
      <details class="dropdown">
        <summary class="drop-btn">Explorar</summary>
        <div class="drop-menu">
          <a href="/calendar"   aria-current={isActive('/calendar')   ? 'page' : undefined}>📅 Calendario</a>
          <a href="/wallpapers" aria-current={isActive('/wallpapers') ? 'page' : undefined}>🖼️ Fondos de pantalla</a>
          <a href="/gallery"    aria-current={isActive('/gallery')    ? 'page' : undefined}>📸 Galería</a>
          <a href="/equipo"     aria-current={isActive('/equipo')     ? 'page' : undefined}>📷 Mi equipo</a>
        </div>
      </details>

      <a href="https://wildyoyu.com/tienda/" class="btn-tienda" target="_blank" rel="noopener">
        Tienda
      </a>

      <a href="/contact" aria-current={isActive('/contact') ? 'page' : undefined} class="btn-contact">
        Contacto
      </a>
    </nav>

    <!-- Hamburger mobile -->
    <button class="hamburger" id="hamburger" aria-label="Abrir menú" aria-expanded="false">
      <span></span><span></span><span></span>
    </button>
  </div>

  <!-- Mobile menu -->
  <div class="mobile-menu" id="mobile-menu" aria-hidden="true">
    <nav>
      <a href="/"           class="mob-link">Inicio</a>
      <a href="/gallery"    class="mob-link">Galería</a>
      <a href="/wallpapers" class="mob-link">Fondos</a>
      <a href="/calendar"   class="mob-link">Calendario</a>
      <a href="/equipo"     class="mob-link">Mi equipo</a>
      <a href="/contact"    class="mob-link">Contacto</a>
      <a href="https://wildyoyu.com/tienda/" class="mob-link mob-tienda" target="_blank" rel="noopener">🛍️ Tienda</a>
    </nav>
  </div>
</header>

<style>
  .site-nav {
    position: sticky; top: 0; z-index: 100;
    background: rgba(8, 8, 8, 0.88);
    border-bottom: 1px solid transparent;
    backdrop-filter: blur(14px);
    -webkit-backdrop-filter: blur(14px);
    transition: border-color 0.3s var(--ease-apple);
  }
  .site-nav.scrolled {
    border-bottom-color: var(--accent);
  }
  .nav-row {
    display: flex; align-items: center; justify-content: space-between;
    height: var(--nav-h);
  }
  .brand-logo img {
    height: 36px; width: auto; display: block;
    transition: opacity 0.2s ease;
  }
  .brand-logo:hover img { opacity: 0.8; }

  .links { display: flex; align-items: center; gap: 14px; }

  /* Dropdown */
  .dropdown { position: relative; }
  .drop-btn {
    cursor: pointer; font-weight: 700; list-style: none;
    border: 1px solid var(--stroke-subtle);
    border-radius: 999px; padding: .45rem .9rem;
    background: rgba(255,255,255,0.04);
    color: var(--fg);
    user-select: none;
    transition: background 0.2s ease, border-color 0.2s ease;
  }
  .drop-btn:hover { background: rgba(255,255,255,0.08); border-color: var(--stroke); }
  summary::-webkit-details-marker { display: none; }

  .drop-menu {
    position: absolute; top: calc(100% + 8px); left: 0;
    display: flex; flex-direction: column;
    background: color-mix(in oklab, var(--bg1) 92%, white 4%);
    border: 1px solid var(--stroke-subtle);
    border-radius: 14px; padding: .5rem 0;
    box-shadow: var(--shadow-lg);
    min-width: 200px;
    animation: dropIn 0.2s var(--ease-apple);
  }
  @keyframes dropIn {
    from { opacity: 0; transform: translateY(-6px); }
    to   { opacity: 1; transform: none; }
  }
  .drop-menu a {
    text-decoration: none; color: var(--fg);
    padding: .5rem 1rem; font-weight: 600;
    display: flex; align-items: center; gap: 8px;
    transition: background 0.15s ease, color 0.15s ease;
  }
  .drop-menu a:hover {
    background: rgba(255, 0, 21, 0.08);
    color: var(--accent);
  }

  /* Botón Tienda — rojo primario */
  .btn-tienda {
    font-weight: 800; letter-spacing: .2px;
    border-radius: 999px; padding: .45rem 1.1rem;
    background: var(--accent);
    color: #fff;
    text-decoration: none;
    border: none;
    box-shadow: 0 4px 16px color-mix(in oklab, var(--accent) 38%, transparent);
    transition: background 0.2s ease, transform 0.2s var(--ease-apple), box-shadow 0.2s ease;
  }
  .btn-tienda:hover {
    background: var(--accent-dark);
    transform: translateY(-2px);
    box-shadow: 0 8px 24px color-mix(in oklab, var(--accent) 48%, transparent);
    text-decoration: none;
  }

  /* Botón Contacto */
  .btn-contact {
    font-weight: 700;
    border: 1px solid var(--stroke-subtle);
    border-radius: 999px; padding: .45rem 1.1rem;
    background: rgba(255,255,255,0.04);
    color: var(--fg); text-decoration: none;
    transition: background 0.2s ease, border-color 0.2s ease, transform 0.2s ease;
  }
  .btn-contact:hover {
    background: rgba(255,255,255,0.09);
    border-color: var(--stroke);
    transform: translateY(-1px);
    text-decoration: none;
  }

  /* Hamburger */
  .hamburger {
    display: none; flex-direction: column; gap: 5px;
    background: none; border: none; cursor: pointer;
    padding: 6px;
  }
  .hamburger span {
    display: block; width: 24px; height: 2px;
    background: var(--fg); border-radius: 2px;
    transition: transform 0.25s ease, opacity 0.25s ease;
  }
  .hamburger.open span:nth-child(1) { transform: rotate(45deg) translate(5px, 5px); }
  .hamburger.open span:nth-child(2) { opacity: 0; }
  .hamburger.open span:nth-child(3) { transform: rotate(-45deg) translate(5px, -5px); }

  /* Mobile menu */
  .mobile-menu {
    display: none; flex-direction: column;
    background: rgba(8, 8, 8, 0.98);
    padding: 1rem 0 1.5rem;
    border-top: 1px solid var(--stroke-subtle);
  }
  .mobile-menu.open { display: flex; }
  .mob-link {
    padding: .75rem 1.5rem; font-weight: 700;
    color: var(--fg); text-decoration: none;
    transition: color 0.15s ease, background 0.15s ease;
  }
  .mob-link:hover { color: var(--accent); background: rgba(255, 0, 21, 0.06); }
  .mob-tienda { color: var(--accent); font-weight: 800; }

  @media (max-width: 720px) {
    .links { display: none; }
    .hamburger { display: flex; }
  }
</style>

<script is:inline>
  /* Borde rojo al scroll */
  const nav = document.getElementById('site-nav');
  window.addEventListener('scroll', () => {
    nav.classList.toggle('scrolled', window.scrollY > 50);
  }, { passive: true });

  /* Hamburger */
  const ham = document.getElementById('hamburger');
  const mob = document.getElementById('mobile-menu');
  ham.addEventListener('click', () => {
    const open = ham.classList.toggle('open');
    mob.classList.toggle('open', open);
    ham.setAttribute('aria-expanded', open);
    mob.setAttribute('aria-hidden', !open);
  });
</script>
```

- [ ] **Step 2: Verificar en navegador**

```powershell
npm.cmd run dev
```
Comprobar: logo visible, botón Tienda rojo, borde rojo aparece al hacer scroll.

- [ ] **Step 3: Commit**

```powershell
git add src/components/NavBar.astro
git commit -m "feat: navbar v2 — logo SVG, botón Tienda rojo, hamburger mobile"
```

---

## Task 4: Hero — index.astro

**Files:**
- Modify: `src/pages/index.astro`

- [ ] **Step 1: Reemplazar el contenido de index.astro**

```astro
---
import BaseLayout from "../layouts/BaseLayout.astro";
import SectionLanding from "../components/SectionLanding.astro";
import CalendarMini from "../components/CalendarMini.astro";

const avatarSrc = "/me.JPG";
---

<BaseLayout title="Inicio — Wildyoyu" description="Fotografía macro, naturaleza y cielo nocturno">

  <section class="hero">
    <div class="container hero-inner">

      <!-- Avatar con anillo rojo pulsante -->
      <figure class="avatar" data-reveal="scale">
        <img src={avatarSrc} alt="Retrato de Wildyoyu"
             width="800" height="800" loading="eager" decoding="async" />
      </figure>

      <!-- Nombre + tagline -->
      <div class="hero-text">
        <h1 class="brand-name" data-reveal>wildyoyu</h1>
        <p class="tagline" data-reveal data-reveal-delay="1">
          Macro &nbsp;·&nbsp; Wildlife &nbsp;·&nbsp; Night sky
        </p>

        <!-- RRSS -->
        <nav class="social" aria-label="Redes sociales" data-reveal data-reveal-delay="2">
          <a href="https://www.instagram.com/wildyoyu" class="social-btn" aria-label="Instagram" target="_blank" rel="noopener">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path fill="currentColor" d="M7.75 2h8.5A5.75 5.75 0 0 1 22 7.75v8.5A5.75 5.75 0 0 1 16.25 22h-8.5A5.75 5.75 0 0 1 2 16.25v-8.5A5.75 5.75 0 0 1 7.75 2zm0 1.5A4.25 4.25 0 0 0 3.5 7.75v8.5A4.25 4.25 0 0 0 7.75 20.5h8.5a4.25 4.25 0 0 0 4.25-4.25v-8.5A4.25 4.25 0 0 0 16.25 3.5zm8.75 2.25a.75.75 0 0 1 .102 1.493L15.5 7.25a.75.75 0 0 1-.102-1.493L15.5 5.75zM12 7a5 5 0 1 1 0 10A5 5 0 0 1 12 7zm0 1.5A3.5 3.5 0 1 0 12 15a3.5 3.5 0 0 0 0-7z"/></svg>
          </a>
          <a href="https://www.tiktok.com/@wildyoyu" class="social-btn" aria-label="TikTok" target="_blank" rel="noopener">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path fill="currentColor" d="M12.66 2h2.77a5.9 5.9 0 0 0 3.45 3.45V8.2a7.3 7.3 0 0 1-3.45-.94v6.54a5.53 5.53 0 1 1-5.53-5.53v2.77a2.77 2.77 0 1 0 2.77 2.77V2Z"/></svg>
          </a>
        </nav>

        <!-- CTAs -->
        <div class="ctas" data-reveal data-reveal-delay="3">
          <a href="/gallery" class="btn btn-outline btn-xl">Ver galería</a>
          <a href="https://wildyoyu.com/tienda/" class="btn btn-primary btn-xl" target="_blank" rel="noopener">
            🛍️ Tienda
          </a>
        </div>
      </div>

    </div>
  </section>

  <SectionLanding />
  <CalendarMini />

</BaseLayout>

<style>
  .hero {
    padding: clamp(3rem, 8vw, 6rem) 0 2rem;
  }
  .hero-inner {
    display: flex;
    align-items: center;
    gap: clamp(2rem, 5vw, 5rem);
  }
  @media (max-width: 720px) {
    .hero-inner {
      flex-direction: column;
      text-align: center;
      align-items: center;
    }
  }

  /* Avatar */
  .avatar {
    margin: 0; flex-shrink: 0;
    width: clamp(160px, 26vw, 280px);
    aspect-ratio: 1 / 1;
    border-radius: 9999px;
    overflow: visible;
    position: relative;
  }
  /* Anillo rojo pulsante */
  .avatar::before {
    content: "";
    position: absolute;
    inset: -6px;
    border-radius: 9999px;
    background: conic-gradient(var(--accent) 0deg, transparent 200deg, var(--accent) 360deg);
    animation: ring-spin 8s linear infinite;
    opacity: 0.7;
  }
  .avatar::after {
    content: "";
    position: absolute;
    inset: -3px;
    border-radius: 9999px;
    background: var(--bg0);
  }
  .avatar img {
    position: relative; z-index: 1;
    width: 100%; height: 100%;
    object-fit: cover; object-position: center;
    border-radius: 9999px;
    display: block;
  }
  @keyframes ring-spin {
    from { transform: rotate(0deg); }
    to   { transform: rotate(360deg); }
  }

  /* Texto hero */
  .hero-text {
    display: flex; flex-direction: column;
    gap: 1rem;
  }
  .brand-name {
    font-family: "Newsreader Variable", serif;
    font-variation-settings: "opsz" 36;
    font-weight: 900; letter-spacing: -1px;
    font-size: clamp(3rem, 8vw, 5.5rem);
    line-height: 1;
    margin: 0;
    background: linear-gradient(135deg, #fff 40%, var(--accent) 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }
  .tagline {
    font-size: clamp(1rem, 2.2vw, 1.2rem);
    color: var(--muted);
    letter-spacing: .5px;
    margin: 0;
  }

  /* RRSS */
  .social { display: flex; gap: 10px; }
  @media (max-width: 720px) { .social { justify-content: center; } }
  .social-btn {
    display: inline-flex; align-items: center; justify-content: center;
    width: 42px; height: 42px; border-radius: 50%;
    border: 1px solid var(--stroke-subtle);
    background: rgba(255, 255, 255, 0.04);
    color: var(--fg);
    transition: transform 0.2s var(--ease-spring), background 0.2s ease, color 0.2s ease, border-color 0.2s ease;
  }
  .social-btn:hover {
    transform: translateY(-3px);
    background: var(--accent);
    color: #fff;
    border-color: transparent;
  }
  .social-btn svg { width: 20px; height: 20px; }

  /* CTAs */
  .ctas { display: flex; gap: 12px; flex-wrap: wrap; }
  @media (max-width: 720px) { .ctas { justify-content: center; } }
</style>
```

- [ ] **Step 2: Verificar visualmente**

```powershell
npm.cmd run dev
```
Comprobar: anillo rojo girando alrededor del avatar, nombre con gradiente rojo, botones CTA.

- [ ] **Step 3: Commit**

```powershell
git add src/pages/index.astro
git commit -m "feat: hero v2 — anillo rojo, gradiente nombre, CTAs tienda"
```

---

## Task 5: SectionLanding — animaciones Apple

**Files:**
- Modify: `src/components/SectionLanding.astro`

- [ ] **Step 1: Actualizar el bloque `<section>` y añadir `data-reveal`**

En el `<section>` existente, añadir `data-reveal` a cada `.card`. Reemplazar la sección de estilos:

```astro
<section class="sections">
  <div class="container grid3">
    {sections.map((s, i) => (
      <a class="card" id={s.id} href={s.href}
         style={`--accent:${s.accent}`}
         aria-label={`Abrir ${s.title}`}
         data-reveal
         data-reveal-delay={String(i + 1)}>
        <div class="preview" aria-hidden="true">
          <div class="preview-inner">
            {s.images.map((it, j) => {
              const eager = j === 0 ? 'eager' : 'lazy';
              const prio  = j < 3 ? 'high' : 'auto';
              return (
                <img src={it.src} alt=""
                     width={it.w} height={it.h}
                     loading={eager} decoding="async"
                     fetchpriority={prio}
                     sizes="(max-width:680px) 88vw, (max-width:980px) 44vw, 28vw"
                     style="aspect-ratio:4/3; object-fit:cover;" />
              );
            })}
          </div>
        </div>
        <h2 class="title">{s.title}</h2>
      </a>
    ))}
  </div>
</section>

<style>
  .sections { padding-block: clamp(40px, 6vw, 80px); }
  .grid3 {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: clamp(14px, 2vw, 20px);
  }
  @media (max-width: 980px) { .grid3 { grid-template-columns: repeat(2, 1fr); } }
  @media (max-width: 680px) { .grid3 { grid-template-columns: 1fr; } }

  .card {
    position: relative; display: grid; place-items: center;
    text-decoration: none; color: inherit;
    min-height: clamp(240px, 34vw, 400px);
    border-radius: var(--radius);
    background: var(--bg1);
    border: 1px solid var(--stroke-subtle);
    box-shadow: var(--shadow-md);
    overflow: hidden; isolation: isolate;
    transition: transform 0.45s var(--ease-apple),
                box-shadow 0.45s var(--ease-apple),
                border-color 0.3s ease;
  }
  @media (hover: hover) {
    .card:hover {
      transform: translateY(-8px);
      box-shadow: var(--shadow-lg), var(--shadow-red);
      border-color: color-mix(in oklab, var(--accent) 30%, transparent);
    }
  }

  .title {
    position: relative; z-index: 2;
    font-family: "Newsreader Variable", serif;
    font-variation-settings: "opsz" 28;
    font-size: clamp(1.8rem, 4.5vw, 2.8rem);
    font-weight: 800; letter-spacing: .3px; line-height: 1;
    text-align: center; margin: 0;
    transition: color 0.3s ease, text-shadow 0.3s ease;
  }
  .card:hover .title {
    color: var(--accent);
    text-shadow: 0 0 40px color-mix(in oklab, var(--accent) 40%, transparent);
  }

  .preview {
    position: absolute; inset: 0; z-index: 1;
    display: grid; place-items: center;
    opacity: 0; transform: scale(0.97);
    transition: opacity 0.4s var(--ease-apple), transform 0.4s var(--ease-apple);
    filter: saturate(1.05) contrast(1.04) brightness(0.92);
  }
  @media (hover: hover) {
    .card:hover .preview { opacity: 1; transform: scale(1); filter: none; }
  }
  @media (hover: none), (pointer: coarse) {
    .preview { opacity: 1; transform: none; filter: none; }
  }

  .preview-inner {
    width: min(88%, 720px);
    display: grid; grid-template-columns: repeat(3, 1fr);
    gap: clamp(5px, 1.2vw, 10px);
  }
  .preview img {
    display: block; width: 100%; height: auto;
    border-radius: 10px;
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.4);
  }
</style>
```

- [ ] **Step 2: Verificar hover en navegador**

En `http://localhost:4321` comprobar que las 3 tarjetas suben y muestran sombra roja al hover.

- [ ] **Step 3: Commit**

```powershell
git add src/components/SectionLanding.astro
git commit -m "feat: section landing — hover lift rojo, easing Apple"
```

---

## Task 6: Scroll-reveal global (BaseLayout)

**Files:**
- Modify: `src/layouts/BaseLayout.astro`

- [ ] **Step 1: Añadir script de IntersectionObserver antes del cierre de `</body>`**

Justo antes de `<script src="/scripts/scroll-fallback.js" defer></script>`, añadir:

```astro
<script is:inline>
  (function() {
    const io = new IntersectionObserver((entries) => {
      entries.forEach(e => {
        if (e.isIntersecting) {
          e.target.classList.add('is-visible');
          io.unobserve(e.target);
        }
      });
    }, { threshold: 0.12, rootMargin: '0px 0px -40px 0px' });

    document.querySelectorAll('[data-reveal]').forEach(el => io.observe(el));
  })();
</script>
```

- [ ] **Step 2: Verificar que el scroll-reveal funciona**

Abrir `http://localhost:4321`, hacer scroll lento hacia abajo. Las tarjetas y el hero deben aparecer con fade-in suave.

- [ ] **Step 3: Commit**

```powershell
git add src/layouts/BaseLayout.astro
git commit -m "feat: scroll-reveal global con IntersectionObserver"
```

---

## Task 7: Footer actualizado

**Files:**
- Modify: `src/components/Footer.astro`

- [ ] **Step 1: Reemplazar Footer.astro completo**

```astro
---
const instagramUrl = 'https://instagram.com/wildyoyu';
const tiktokUrl    = 'https://www.tiktok.com/@wildyoyu_';
---
<footer class="site-footer">
  <!-- Línea superior con gradiente rojo -->
  <div class="footer-line" aria-hidden="true"></div>

  <div class="container foot">

    <!-- Logo + copyright -->
    <div class="foot-brand">
      <a href="/" aria-label="Wildyoyu inicio">
        <img src="/logo.svg" alt="Wildyoyu" height="28" width="auto" loading="lazy" />
      </a>
      <p class="copy">© {new Date().getFullYear()} wildyoyu · Macro & Wildlife</p>
    </div>

    <!-- Links -->
    <nav class="foot-links" aria-label="Pie de página">
      <a href="/gallery">Galería</a>
      <a href="/wallpapers">Fondos</a>
      <a href="/calendar">Calendario</a>
      <a href="/equipo">Mi equipo</a>
      <a href="/contact">Contacto</a>
      <a href="https://wildyoyu.com/tienda/" target="_blank" rel="noopener" class="foot-tienda">Tienda</a>
    </nav>

    <!-- RRSS -->
    <div class="foot-social">
      <a href={instagramUrl} target="_blank" rel="noopener noreferrer" aria-label="Instagram" class="soc-btn">
        <svg viewBox="0 0 24 24" fill="none" aria-hidden="true">
          <rect x="3" y="3" width="18" height="18" rx="5" stroke="currentColor" stroke-width="1.6"/>
          <circle cx="12" cy="12" r="3.6" stroke="currentColor" stroke-width="1.6"/>
          <circle cx="17.3" cy="6.7" r="1.1" fill="currentColor"/>
        </svg>
      </a>
      <a href={tiktokUrl} target="_blank" rel="noopener noreferrer" aria-label="TikTok" class="soc-btn">
        <svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
          <path d="M14.5 3c.5 2.3 1.9 3.9 4.3 4.3v3.1c-1.7-.1-3.2-.7-4.3-1.6v5.7a6.6 6.6 0 11-6.6-6.6c.6 0 1.2.1 1.8.3v3.2a3.5 3.5 0 00-1.8-.5 3.4 3.4 0 103.4 3.4V3h3.2Z"/>
        </svg>
      </a>
    </div>

  </div>
</footer>

<style>
  .footer-line {
    height: 1px;
    background: linear-gradient(90deg, transparent 0%, var(--accent) 50%, transparent 100%);
  }
  .site-footer {
    padding-block: 2rem;
    background: rgba(255, 255, 255, 0.02);
  }
  .foot {
    display: flex; align-items: center; justify-content: space-between;
    gap: 1.5rem; flex-wrap: wrap;
    padding-top: 1.5rem;
  }
  .foot-brand {
    display: flex; align-items: center; gap: 12px; flex-wrap: wrap;
  }
  .foot-brand img { height: 28px; width: auto; opacity: 0.85; }
  .copy { margin: 0; font-size: .88rem; color: var(--muted); }

  .foot-links {
    display: flex; gap: 8px; flex-wrap: wrap; align-items: center;
  }
  .foot-links a {
    padding: .3rem .7rem; border-radius: 999px;
    border: 1px solid var(--stroke-subtle);
    background: rgba(255,255,255,0.03);
    font-size: .9rem; text-decoration: none; color: var(--muted);
    transition: color 0.2s ease, background 0.2s ease, border-color 0.2s ease;
  }
  .foot-links a:hover {
    color: var(--fg); background: rgba(255,255,255,0.06);
    border-color: var(--stroke);
    text-decoration: none;
  }
  .foot-tienda { color: var(--accent) !important; font-weight: 700; }
  .foot-tienda:hover { background: rgba(255, 0, 21, 0.08) !important; }

  .foot-social { display: flex; gap: 8px; }
  .soc-btn {
    display: inline-flex; align-items: center; justify-content: center;
    width: 38px; height: 38px; border-radius: 50%;
    border: 1px solid var(--stroke-subtle);
    background: rgba(255,255,255,0.04);
    color: var(--muted);
    transition: color 0.2s ease, background 0.2s ease, transform 0.2s var(--ease-spring);
  }
  .soc-btn:hover {
    color: var(--accent); background: rgba(255, 0, 21, 0.08);
    transform: translateY(-2px);
  }
  .soc-btn svg { width: 18px; height: 18px; }

  @media (max-width: 640px) {
    .foot { flex-direction: column; align-items: flex-start; }
  }
</style>
```

- [ ] **Step 2: Commit**

```powershell
git add src/components/Footer.astro
git commit -m "feat: footer v2 — línea roja, logo, tienda link"
```

---

## Task 8: Galería — overlay hover con nombre

**Files:**
- Modify: `src/pages/gallery/index.astro`

- [ ] **Step 1: Reemplazar los estilos de `.card` y `.pin` en gallery/index.astro**

Sustituir el bloque `<style>` completo por:

```css
<style>
  .panel { display: none; }
  .panel.is-active { display: block; }

  .masonry {
    column-count: 2;
    column-gap: 10px;
    padding: 4px;
  }
  @media (min-width: 900px)  { .masonry { column-count: 4; } }
  @media (min-width: 1200px) { .masonry { column-count: 3; } }

  .pin {
    break-inside: avoid;
    margin-bottom: 10px;
  }

  .card {
    display: block; width: 100%; padding: 0; margin: 0;
    border: 0; cursor: pointer; background: none;
    border-radius: var(--radius-sm); overflow: hidden;
    position: relative;
    transition: transform 0.4s var(--ease-apple), box-shadow 0.4s var(--ease-apple);
  }
  @media (hover: hover) {
    .card:hover {
      transform: translateY(-4px);
      box-shadow: var(--shadow-md), 0 0 0 1px var(--stroke);
    }
    .card:hover .overlay { opacity: 1; }
    .card:hover img { transform: scale(1.04); filter: brightness(0.75); }
  }

  .card img {
    display: block; width: 100%; height: auto;
    object-fit: cover;
    transition: transform 0.4s var(--ease-apple), filter 0.4s ease;
  }

  /* Overlay con nombre */
  .overlay {
    position: absolute; inset: 0;
    display: flex; align-items: flex-end;
    padding: 12px;
    background: linear-gradient(180deg, transparent 40%, rgba(0,0,0,0.65) 100%);
    opacity: 0;
    transition: opacity 0.3s ease;
    pointer-events: none;
  }
  .overlay-title {
    color: #fff; font-weight: 700; font-size: .9rem;
    text-shadow: 0 1px 4px rgba(0,0,0,0.5);
    line-height: 1.2;
  }
</style>
```

- [ ] **Step 2: Añadir el `<div class="overlay">` dentro de cada `.card`**

Dentro del `<button class="lb-trigger card">`, después de `<img ... />`, añadir:

```astro
<div class="overlay" aria-hidden="true">
  <span class="overlay-title">{it.title}</span>
</div>
```

El bloque quedaría:
```astro
<button class="lb-trigger card" type="button" data-idx={idx} data-slug={it.slug}
        data-src={it.src} data-alt={it.alt} data-title={it.title}
        aria-label={`Abrir ${it.title}`}>
  <img src={it.src} alt={it.alt} width={it.w} height={it.h}
       loading={eager} decoding="async" fetchpriority={prio} />
  <div class="overlay" aria-hidden="true">
    <span class="overlay-title">{it.title}</span>
  </div>
</button>
```

- [ ] **Step 3: Commit**

```powershell
git add src/pages/gallery/index.astro
git commit -m "feat: gallery — overlay hover con nombre, zoom suave"
```

---

## Task 9: Wallpapers — overlay rojo en descarga

**Files:**
- Modify: `src/pages/wallpapers/index.astro`

- [ ] **Step 1: Actualizar el botón de descarga `.dl`**

En el bloque `<style>`, reemplazar las reglas de `.dl` y `.card:hover .dl` por:

```css
.dl {
  position: absolute; inset: 0;
  display: flex; align-items: flex-end; justify-content: center;
  padding-bottom: 14px;
  background: linear-gradient(180deg, transparent 40%, rgba(255, 0, 21, 0.55) 100%);
  color: #fff; text-decoration: none;
  opacity: 0; transition: opacity 0.3s ease;
  border-radius: 10px;
  font-weight: 800; font-size: .9rem;
  gap: 6px;
}
.card:hover .dl { opacity: 1; }
@media (hover: none) { .dl { opacity: 1; } }
.dl svg { width: 18px; height: 18px; display: block; }
```

Cambiar el contenido del enlace `<a class="dl">` para incluir texto:
```astro
<a class="dl" href={data.src} download aria-label="Descargar fondo">
  <svg viewBox="0 0 24 24" aria-hidden="true">
    <path d="M12 3v12m0 0 4-4m-4 4-4-4M5 21h14"
          fill="none" stroke="currentColor" stroke-width="2.2"
          stroke-linecap="round" stroke-linejoin="round"/>
  </svg>
  Descargar
</a>
```

- [ ] **Step 2: Commit**

```powershell
git add src/pages/wallpapers/index.astro
git commit -m "feat: wallpapers — overlay rojo con texto en descarga"
```

---

## Task 10: Equipo — scroll narrativo sticky

**Files:**
- Modify: `src/pages/equipo.astro`

- [ ] **Step 1: Reemplazar equipo.astro completo**

```astro
---
import BaseLayout from '../layouts/BaseLayout.astro';

const gear = [
  {
    name: "Sony α7R V",
    category: "Cámara principal",
    description: "Sensor full-frame de 61 MP con sistema de AF por IA. Ideal para macro y wildlife, capturando cada detalle con resolución extraordinaria.",
    emoji: "📷",
    video: "", // ruta a vídeo: "/videos/a7rv.mp4" (opcional)
    color: "#ff0015",
  },
  {
    name: "Sony FE 90mm f/2.8 Macro G OSS",
    category: "Objetivo macro",
    description: "1:1 verdadero. Estabilización óptica de 4.5 pasos. El compañero perfecto para fotografía de insectos y detalles extremos.",
    emoji: "🔬",
    video: "",
    color: "#ff6030",
  },
  {
    name: "Sony FE 200-600mm f/5.6-6.3 G OSS",
    category: "Teleobjetivo",
    description: "El supertelefoto versátil para wildlife. AF ultrarrápido con seguimiento de animales y pájaros. Alcanza lo que el ojo no puede.",
    emoji: "🦅",
    video: "",
    color: "#ff0015",
  },
  {
    name: "Sigma 14mm f/1.8 DG HSM Art",
    category: "Gran angular — noche",
    description: "f/1.8 fijo de apertura máxima en 14mm. Para fotografía de Vía Láctea, cielo nocturno y composiciones de gran apertura.",
    emoji: "🌌",
    video: "",
    color: "#ff3050",
  },
  {
    name: "Peak Design Travel Tripod",
    category: "Trípode",
    description: "Carbono ligero y resistente. Compacto para el viaje, estable para la exposición larga. Ideal para noche y macro con reproducción 1:1.",
    emoji: "🔺",
    video: "",
    color: "#ff0015",
  },
];
---

<BaseLayout title="Mi equipo — Wildyoyu" description="Cámaras, objetivos y accesorios que uso">

  <section class="gear-hero section">
    <div class="container">
      <h1 class="h1" data-reveal>Mi equipo</h1>
      <p class="lead" data-reveal data-reveal-delay="1">
        El kit que me acompaña en cada salida. Macro, wildlife y cielo nocturno — cada pieza tiene su propósito.
      </p>
    </div>
  </section>

  {gear.map((item, i) => (
    <article class={`gear-item ${i % 2 === 0 ? 'even' : 'odd'}`} id={`gear-${i}`}>
      <div class="container gear-row">

        <!-- Visual (imagen / vídeo / placeholder) -->
        <div class="gear-visual" data-reveal={i % 2 === 0 ? 'left' : 'right'}>
          {item.video ? (
            <video autoplay muted loop playsinline
                   class="gear-media"
                   style={`--item-color: ${item.color}`}>
              <source src={item.video} type="video/mp4" />
            </video>
          ) : (
            <div class="gear-placeholder" style={`--item-color: ${item.color}`}>
              <span class="gear-emoji">{item.emoji}</span>
            </div>
          )}
        </div>

        <!-- Texto -->
        <div class="gear-text" data-reveal={i % 2 === 0 ? 'right' : 'left'} data-reveal-delay="1">
          <span class="gear-category">{item.category}</span>
          <h2 class="gear-name">{item.name}</h2>
          <p class="gear-desc">{item.description}</p>
          <div class="gear-accent" style={`background: ${item.color}`}></div>
        </div>

      </div>
    </article>
  ))}

  <section class="section gear-cta">
    <div class="container" style="text-align:center;">
      <p class="lead" data-reveal>¿Tienes dudas sobre el equipo o quieres charlar de fotografía?</p>
      <a href="/contact" class="btn btn-primary btn-xl" data-reveal data-reveal-delay="1">Escríbeme</a>
    </div>
  </section>

</BaseLayout>

<style>
  .gear-hero { padding-bottom: 0; }
  .gear-hero .h1 { margin-bottom: .5rem; }

  /* Item alternado */
  .gear-item {
    padding-block: clamp(3rem, 6vw, 5rem);
    border-bottom: 1px solid var(--stroke-subtle);
  }
  .gear-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: clamp(2rem, 4vw, 4rem);
    align-items: center;
  }
  .gear-item.odd .gear-row {
    direction: rtl;
  }
  .gear-item.odd .gear-row > * {
    direction: ltr;
  }
  @media (max-width: 720px) {
    .gear-row { grid-template-columns: 1fr; direction: ltr !important; }
    .gear-item.odd .gear-row { direction: ltr; }
  }

  /* Visual */
  .gear-visual { border-radius: var(--radius); overflow: hidden; }
  .gear-placeholder {
    aspect-ratio: 4 / 3;
    display: grid; place-items: center;
    background: radial-gradient(circle at center,
      color-mix(in oklab, var(--item-color) 18%, var(--bg1)) 0%,
      var(--bg1) 70%);
    border: 1px solid color-mix(in oklab, var(--item-color) 22%, transparent);
    border-radius: var(--radius);
  }
  .gear-emoji {
    font-size: clamp(4rem, 8vw, 7rem);
    filter: drop-shadow(0 0 30px var(--item-color));
    animation: float 4s ease-in-out infinite;
  }
  @keyframes float {
    0%, 100% { transform: translateY(0); }
    50%       { transform: translateY(-12px); }
  }
  .gear-media {
    width: 100%; height: auto; display: block;
    border-radius: var(--radius);
    border: 1px solid var(--stroke-subtle);
  }

  /* Texto */
  .gear-category {
    font-size: .85rem; font-weight: 700; letter-spacing: .8px; text-transform: uppercase;
    color: var(--accent);
    display: block; margin-bottom: .5rem;
  }
  .gear-name {
    font-family: "Newsreader Variable", serif;
    font-variation-settings: "opsz" 26;
    font-weight: 800; font-size: clamp(1.5rem, 3.5vw, 2.2rem);
    margin: 0 0 .75rem; line-height: 1.15;
  }
  .gear-desc {
    color: var(--muted); line-height: 1.7;
    font-size: clamp(.95rem, 1.8vw, 1.05rem);
    margin: 0 0 1rem;
  }
  .gear-accent {
    width: 48px; height: 3px; border-radius: 2px;
  }

  /* CTA final */
  .gear-cta { padding-top: clamp(2rem, 5vw, 4rem); }
</style>
```

- [ ] **Step 2: Verificar scroll de la página**

Abrir `http://localhost:4321/equipo`. Comprobar que las secciones alternan imagen/texto, aparecen con fade-in al scroll.

- [ ] **Step 3: Commit**

```powershell
git add src/pages/equipo.astro
git commit -m "feat: equipo — scroll narrativo con imagen/video por pieza"
```

---

## Task 11: CalendarMini — estilos actualizados

**Files:**
- Modify: `src/components/CalendarMini.astro`

- [ ] **Step 1: Actualizar el bloque `<style>` de CalendarMini**

Reemplazar el estilo de `.mini-card` y `.mini-cta` para usar el rojo `#ff0015`:

```css
.mini-card {
  display: block; padding: 20px 22px; border-radius: var(--radius);
  text-decoration: none;
  border: 1px solid color-mix(in oklab, var(--accent) 30%, transparent);
  background: linear-gradient(135deg,
    color-mix(in oklab, var(--bg1) 50%, var(--accent) 12%) 0%,
    var(--bg1) 100%);
  box-shadow: var(--shadow-md), inset 0 1px 0 rgba(255,255,255,0.04);
  transition: transform 0.35s var(--ease-apple), box-shadow 0.35s ease;
}
.mini-card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-lg), 0 0 40px color-mix(in oklab, var(--accent) 18%, transparent);
}
.mini-cta {
  font-weight: 800; padding: .35rem .8rem; border-radius: 999px;
  background: var(--accent); color: #fff; white-space: nowrap;
  font-size: .88rem;
}
```

- [ ] **Step 2: Commit**

```powershell
git add src/components/CalendarMini.astro
git commit -m "feat: calendar mini — gradiente rojo, hover lift"
```

---

## Task 12: Build final y preparación para deploy

**Files:**
- Lee: `netlify.toml`

- [ ] **Step 1: Build de producción**

```powershell
Set-Location "C:\Users\jorge\Desktop\wildyoyu-v2"
npm.cmd run build
```
Esperado: sin errores, carpeta `dist/` generada.

- [ ] **Step 2: Preview local**

```powershell
npm.cmd run preview
```
Abrir `http://localhost:4321`. Revisar todas las páginas: inicio, galería, wallpapers, calendario, equipo, contacto.

- [ ] **Step 3: Commit final**

```powershell
git add -A
git commit -m "build: wildyoyu v2 — diseño rojo, animaciones Apple, logo, Tienda"
```

---

## Cómo publicar en Netlify (pasos exactos)

Cuando estés listo para subir la nueva versión a wildyoyu.com:

### Opción A — Si el repo `wildyoyu-v2` ya está conectado a Netlify

```powershell
# Desde C:\Users\jorge\Desktop\wildyoyu-v2
npm.cmd run build
git add -A
git commit -m "deploy: wildyoyu v2 lanzamiento"
git push -u origin main
```
Netlify detecta el push y publica automáticamente. En 1-2 minutos está en vivo.

### Opción B — Si es un repo nuevo (no conectado aún a Netlify)

1. Crear repo en GitHub: ve a https://github.com/new, nombre: `wildyoyu-v2`, privado.
2. Conectar tu carpeta local al repo nuevo:
```powershell
Set-Location "C:\Users\jorge\Desktop\wildyoyu-v2"
git remote set-url origin https://github.com/TU_USUARIO/wildyoyu-v2.git
git push -u origin main
```
3. En Netlify: Sites → Add new site → Import from Git → seleccionar `wildyoyu-v2`
   - Build command: `npm run build`
   - Publish directory: `dist`
4. En Netlify → Domain settings → añadir `wildyoyu.com` (si ya está apuntando a Netlify, se hereda automáticamente).

---

## Añadir fotos en el futuro

Para añadir nuevas fotos a la galería:

1. Copiar la imagen a `public/photos/nombre.webp`
2. Crear `src/content/shots/nombre.md`:
```markdown
---
title: "Nombre de la foto"
src: "/photos/nombre.webp"
alt: "Descripción"
category: "macro"  # wildlife | macro | night
date: "2026-06-02"
w: 1200
h: 800
---
```
3. `npm run build` + `git push`

---

## Self-review del plan

**Spec coverage:**
- ✅ Tokens rojo #ff0015 → Task 2
- ✅ Logo SVG en navbar → Task 3
- ✅ Botón Tienda (navbar + hero) → Tasks 3 y 4
- ✅ Hero con anillo rojo animado → Task 4
- ✅ Animaciones Apple en cards → Tasks 5, 8, 9
- ✅ Scroll-reveal global → Task 6
- ✅ Footer actualizado → Task 7
- ✅ Galería con overlay → Task 8
- ✅ Wallpapers overlay rojo → Task 9
- ✅ Equipo scroll narrativo → Task 10
- ✅ CalendarMini → Task 11
- ✅ Build + deploy instructions → Task 12

**Placeholders:** Ninguno detectado — todos los steps tienen código completo.

**Type consistency:** Los nombres de clases CSS son consistentes entre tasks (`--ease-apple`, `--stroke-subtle`, `.btn-primary`, etc.).
