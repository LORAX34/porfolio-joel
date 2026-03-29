# Joel Lopez Arrocha — Portfolio

Portfolio profesional de modelo construido con Astro.

## 🚀 Despliegue en Vercel

### Opción 1: Conectar repositorio de GitHub
1. Ve a [vercel.com](https://vercel.com) e inicia sesión
2. Haz clic en "New Project"
3. Importa el repositorio `LORAX34/porfolio_joel`
4. Vercel detectará Astro automáticamente
5. Haz clic en "Deploy"

### Opción 2: Con Vercel CLI
```bash
npm i -g vercel
vercel login
vercel
```

## 🛠️ Desarrollo local

```bash
npm install
npm run dev
```

El servidor se abrirá en `http://localhost:4321`

## 📁 Estructura del proyecto

```
├── public/
│   ├── favicon.svg
│   └── images/
├── src/
│   ├── layouts/Layout.astro
│   ├── components/
│   │   ├── Navbar.astro
│   │   ├── Hero.astro
│   │   ├── About.astro
│   │   ├── Gallery.astro
│   │   ├── Collaborations.astro
│   │   ├── Contact.astro
│   │   └── Footer.astro
│   ├── pages/index.astro
│   └── styles/global.css
└── astro.config.mjs
```

## 📸 Para personalizar

1. Reemplaza las fotos placeholder en `public/images/`
2. Actualiza los datos en cada componente
3. Cambia el email de contacto en `Contact.astro`
4. Actualiza el nombre de las marcas en `Collaborations.astro`