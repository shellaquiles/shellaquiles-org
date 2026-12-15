# Blog Management Workflow

> **[SYSTEM PROMPT]**
> Follow this exact algorithm when asked to add, update, or remove a blog post.

## Data Structure
The blog data lives in two places:
1. `src/data/posts.json`: Array of metadata.
2. `src/data/posts/*.md`: The Markdown content.

## Workflow: Creating a New Post
1. **Create the Markdown file**: Add the `.md` file in `src/data/posts/` using the slug as the filename (e.g., `my-post.md`).
2. **Format the Markdown**: Do NOT use frontmatter. Write the pure markdown content starting with headers, bold text, or code blocks.
3. **Update JSON**: Add the metadata object to the BEGINNING of the array in `src/data/posts.json`:
   ```json
   {
     "id": "my-post",
     "title": "My Post",
     "slug": "my-post",
     "date": "YYYY-MM-DD",
     "author": "Author Name",
     "category": "Tutorial",
     "tags": ["tag1", "tag2"],
     "excerpt": "Short description."
   }
   ```
   *CRITICAL*: The `slug` value must EXACTLY match the filename without the `.md` extension.
4. **Validación SEO 360° & Difusión Orgánica**:
   - Asegurar que el post funcione como complemento SEO del proyecto correspondiente.
   - Enlaces orgánicos bidireccionales: app en vivo / demo, repo en GitHub, descargas/releases o docs.
   - Difusión de valor (ingeniería, retos, arquitectura, estándares) sin sonar a publicidad forzada.
   - Metadatos con palabras clave reales y extracto conciso.
5. **Compile**: Run `npm run copy` to sync data to the `dist/` folder.

## Convenciones Reales de los Posts de Proyecto
- Los posts existentes **sí usan frontmatter** (`title`, `subtitle`, `author`, `date`, `category`, `tags`, `version`, `lang`) y la estructura: `# $ cat proyectos/<nombre>.txt`, bloque `[!NOTE]` de definición, imagen `post-preview-image`, bloque `[!TIP]` con botones, secciones `## 01.` numeradas, tabla de componentes, "Conexión con el Ecosistema", FAQ con `[!IMPORTANT]` y cierre ```` ```text STATUS ...``` ````. Copia un post existente como plantilla.
- **Preview obligatorio:** imagen 1200x630 en `assets/previews/` (si no hay captura estable, genérala de marca; headless Chromium sirve).
- **Atemporal:** sin precios, costos de envío, listas de productos ni versiones que cambien. Remite al sitio del proyecto.
- Puede explicar el stack ("los fierros"), pero sin nombres de archivos internos, rutas, IDs ni secretos.
- Título <= ~60 caracteres y extracto <= 160.
- Al publicar un proyecto nuevo también: añade la entrada en `sitemap.xml`, la tarjeta en `proyectos.html` y, si aplica, nav/footer. Si cambias el slug, renombra el `.md`, `posts.json` y `sitemap.xml`.

## Workflow: Editing a Post
1. Edit the markdown file in `src/data/posts/[slug].md`.
2. Edit the metadata in `src/data/posts.json` if necessary.
3. Run `npm run copy`.

## Troubleshooting
If the user reports a post is not showing:
- Validate JSON syntax in `posts.json`.
- Ensure the slug in `posts.json` matches the markdown filename exactly.
- Run `npm run copy`.
