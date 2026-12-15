# Project Structure

> **[SYSTEM PROMPT]**
> This file dictates the organizational rules of the repository. You must adhere to them strictly.

## Organization
- **`src/`**: All source code (CSS, JavaScript, data, assets).
- **`scripts/`**: Development and production bash/python scripts.
- **`dist/`**: Compiled output. **Never edit files in `dist/` directly.**
- **`.agents/`**: Agentic workspace containing system instructions and skills.

## Separation of Concerns
1. **Source Code vs Configuration**: Keep source code strictly in `src/`.
2. **Build Output**: The `dist/` directory is generated and ignored by Git. Do not track it.

## Naming Conventions
- **CSS Partials**: Prefix with `_` (e.g., `_components.css`).
- **Main CSS**: No prefix (e.g., `main.css`).
- **JS Modules**: Use PascalCase (e.g., `BlogManager.js`).
- **JS Utilities**: Use PascalCase + Utils (e.g., `AnimationUtils.js`).
- **JS Main**: Use camelCase (e.g., `main.js`).

## Integración con La Tiendita (repo externo)
- La tienda vive en OTRO repositorio (`/data/www/store/tiendita/`, sitio `tienda.shellaquiles.org`, pagos en `pagos.shellaquiles.org`). **Este repo solo la promueve**; NO modifiques ni copies su código aquí.
- Puntos de contacto en este repo: enlace "Tienda" en el nav y el footer de `index.html` y `proyectos.html`, bloque editorial `#tienda` (`.editorial-card-wide`) en el home, tarjeta en `proyectos.html` (2.ª posición) y el post `la-tiendita-shellaquiles-tienda-oficial-de-la-comunidad`.
- Dato estable que puede mencionarse: el 15% de cada compra se dona a Python CDMX.
- **MUST NOT** escribir precios, costos de envío ni catálogo concreto en este sitio: cambian en la tienda.
