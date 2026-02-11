# Para Estefanía — Mi amor

Página hecha con cariño para Estefanía.

## Subir a Render (manual, sin usar la terminal)

Render **no permite** subir archivos a mano (tipo arrastrar una carpeta). Solo despliega desde un repositorio de **GitHub** o GitLab. Lo más parecido a “manual” es esto:

### Paso 1: Subir la carpeta a GitHub desde el navegador

1. Entra en [github.com](https://github.com), inicia sesión y pulsa **New** para crear un repositorio.
2. Ponle nombre (ej: `para-estefania`), déjalo público y crea el repo (sin README ni .gitignore).
3. En la página del repo verás **“uploading an existing file”** o **“add file” → “upload files”**.
4. Arrastra **toda** la carpeta del proyecto:
   - `index.html`
   - `styles.css`
   - `render.yaml`
   - la carpeta **`images`** (con todas las fotos dentro)
5. Escribe un mensaje de commit (ej: “Primera subida”) y pulsa **Commit changes**.

Así habrás “subido el proyecto manualmente” a GitHub, sin instalar Git ni usar la terminal.

### Paso 2: Conectar ese repo con Render

1. Entra en [render.com](https://render.com) e inicia sesión.
2. **New** → **Static Site**.
3. Conecta tu cuenta de GitHub si no lo has hecho y **elige el repositorio** que acabas de crear.
4. Configuración:
   - **Name:** el que quieras (ej: `para-estefania`).
   - **Branch:** `main`.
   - **Build command:** déjalo vacío o escribe: `echo "OK"`.
   - **Publish directory:** `.` (un punto).
5. Pulsa **Create Static Site**.

En unos minutos tendrás una URL como: `https://para-estefania.onrender.com`.

Si en el repo está el archivo `render.yaml`, Render puede usar esa configuración al crear el sitio.

---

## Si prefieres arrastrar una carpeta (sin GitHub)

En ese caso Render no sirve. Puedes usar **[Netlify Drop](https://app.netlify.com/drop)**:

1. Entra en [app.netlify.com/drop](https://app.netlify.com/drop).
2. Arrastra la carpeta del proyecto (con `index.html`, `styles.css` e `images`).
3. Te dará una URL al momento (ej: `https://algo-random.netlify.app`).

No hace falta cuenta ni Git; es 100 % manual.

---

Para ver la página en tu PC: abre `index.html` con doble clic en el navegador.
