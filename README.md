# Google TV — Tema para Kino TV (`v1.0.0`)

Tema visual inspirado en **Google TV** y **Material You** diseñado para **Kino TV** en **Móvil** y **Android TV**.

> **Aviso:** Este tema es una creación independiente inspirada en la estética de Google TV. No es un producto oficial ni está afiliado a Google LLC.

---

## Características principales

- **Paleta Material You & Grafito Oscuro:** Fondo degradado grafito (`#101217` → `#141821` → `#1A202E`), superficies pizarra (`#1B1E26` y `#262B36`) y acento principal en azul Google (`#1967D2`) con brillos y detalles en azul cielo (`#8AB4F8`).
- **Logotipo vectorial de 4 colores:** Pantalla redondeada con los colores clásicos (`#4285F4`, `#EA4335`, `#FBBC05`, `#34A853`) y símbolo *Play* blanco junto a la tipografía geométrica `kino`.
- **Optimizado para Móvil y Android TV (`apiVersion: 26`):** Botones y píldoras redondeadas (`buttonRadius: 22`, `chipRadius: 22`), tarjetas suaves (`cardRadius: 18` en TV / `16` en móvil), riel flotante y foco blanco con halo azul cielo (`#8AB4F8`).
- **Personalización segura (`adjustable`):** Incluye variantes de acento Material You (`#1967D2`, `#0B57D0`, `#137333`, `#7627BB`), ajuste de radio de tarjetas, escala tipográfica y fondo.

---

## Instalación en Kino TV

1. Abre **Kino TV** en tu teléfono o Android TV.
2. Ve a **Plugins** → **Instalar desde URL / GitHub** (o pega el enlace del manifiesto).
3. Introduce la URL del repositorio o del archivo `kino-plugin.json`:
   ```text
   https://raw.githubusercontent.com/ElCompitaDanny/kino-theme-google-tv/main/kino-plugin.json
   ```
4. Activa **Google TV** dentro de **Ajustes → Apariencia / Temas**.

---

## Archivos del repositorio

- `kino-plugin.json` — Manifiesto completo del tema (`apiVersion: 26`).
- `plugin.js` — Punto de entrada del plugin.
- `icon.png` — Ícono del tema en `256×256 px`.
- `README.md` — Documentación e instrucciones de instalación.

---

**Autor:** [ElCompitaDanny](https://github.com/ElCompitaDanny)
