# SiteCraft AI — Plantilla de Sitio Web Inicial

Una plantilla moderna, responsiva y multipágina para pequeñas y medianas empresas. Diseñada para personalizarse rápidamente para cualquier cliente — restaurantes, tiendas, servicios profesionales, peluquerías, y más.

## Características

- **Página de inicio** con sección hero, sobre nosotros, servicios, contacto y CTA
- **Página de servicios** con planes de precios, cuadrícula de características y resumen del proceso
- **Página de contacto** con formulario, información de contacto, preguntas frecuentes y selector de presupuesto
- **Diseño responsive** (funciona en celulares, tablets y computadoras)
- **Tailwind CSS** vía CDN (sin necesidad de compilar — solo abrir los archivos HTML)
- **Imágenes generadas con IA** para demostrar la calidad visual
- **Diseño moderno y limpio** usando la fuente Inter y colores azules
- **Navegación con scroll suave** y animaciones de aparición
- **Formularios de contacto funcionales** (modo demo — registra en consola)

## Archivos

```
starter-template/
├── index.html              # Página de inicio
├── pages/
│   ├── servicios.html      # Servicios y precios
│   └── contacto.html       # Contacto con formulario
├── images/
│   ├── hero-banner.png     # Fondo de la sección hero
│   ├── about-us.png        # Imagen "Sobre nosotros"
│   ├── service-icon-1.png  # Icono de Diseño Web
│   ├── service-icon-2.png  # Icono de Consultoría
│   └── service-icon-3.png  # Icono de Marketing
└── README.md               # Este archivo
```

## Cómo Personalizar para un Cliente

### 1. Reemplazar textos
Buscá estas cadenas en todos los archivos HTML y reemplazalas con la información del cliente:

| Texto | Dónde reemplazar |
|---|---|
| `Tu Negocio` / `Nombre del Negocio` | Nombre del negocio |
| `SiteCraft` | Nombre de tu agencia/marca |
| `info@sitencraft.com.ar` | Email del cliente |
| `+54 342 555-1234` | Teléfono del cliente |
| `Santa Fe, Argentina` | Dirección del cliente |
| Descripciones de servicios | Personalizar según lo que ofrece el cliente |
| Precios (`$499`, `$999`, `$1,999`) | Establecer precios reales |

### 2. Reemplazar imágenes
Generá nuevas imágenes usando las herramientas de generación de imágenes de SiteCraft. Reemplazá los archivos en `/images/`:

- **`hero-banner.png`** — Una foto profesional relacionada con la industria del cliente
- **`about-us.png`** — El local, equipo o espacio de trabajo del cliente
- **`service-icon-*.png`** — Iconos o imágenes personalizados para cada servicio

Para generar una imagen hero para un cliente gastronómico:
```
generate_image prompt="Interior acogedor de restaurante con luces cálidas, mesas de madera y comensales felices" filename="/home/team/shared/starter-template/images/hero-banner.png" quality="medium" size="1536x1024"
```

### 3. Personalizar colores
La plantilla usa una paleta de color azul (`brand-50` a `brand-800`). Para cambiarla:

Abrí cada archivo HTML y buscá el bloque `tailwind.config`. Cambiá los colores `brand`. Por ejemplo, para un esquema verde:
```js
colors: {
  brand: {
    50: '#f0fdf4',
    100: '#dcfce7',
    200: '#bbf7d0',
    500: '#22c55e',
    600: '#16a34a',
    700: '#15803d',
    800: '#166534',
  }
}
```

### 4. Ajustar la navegación
Para agregar o quitar páginas, editá la sección de navegación (menú de escritorio y móvil) en cada archivo HTML.

### 5. Conectar el formulario de contacto
El formulario actualmente registra los envíos en la consola del navegador. Para hacerlo funcional:
- Opción A: Usar un servicio de backend de formularios (Formspree, Web3Forms, etc.)
- Opción B: Configurar un endpoint de servidor en `/api/contact`
- Opción C: Usar la acción `mailto:` (menos recomendado)

Ejemplo con Formspree:
```html
<form id="contact-form" action="https://formspree.io/f/yourFormId" method="POST">
```

### 6. Habilitar e-commerce / blog
Para el nivel Premium, podés extender la plantilla con:
- Un archivo `pages/blog.html` para entradas de blog
- Un archivo `pages/tienda.html` para e-commerce (integrar con Shopify, Stripe, etc.)

## Servir el Sitio Localmente

Cualquier servidor de archivos estático funciona. Ejemplo con Python:

```bash
cd /home/team/shared/starter-template
python3 -m http.server 3000
```

O con Node:
```bash
npx serve /home/team/shared/starter-template -l 3000
```

## Despliegue

El sitio es HTML/CSS/JS puro — desplegá en cualquier lado:
- **Netlify** — arrastrá y soltá la carpeta
- **Vercel** — apuntá al repositorio
- **GitHub Pages** — subí a una carpeta `docs/` o rama `gh-pages`
- **Cualquier servidor web** — subí por FTP/SFTP

## Compatibilidad de Navegadores

Funciona en todos los navegadores modernos (Chrome, Firefox, Safari, Edge). Tailwind CDN requiere JavaScript. Para clientes que necesiten soporte sin JavaScript, la plantilla debería compilarse con Tailwind CLI (consultar al lead si es necesario).

---

*Construido por SiteCraft AI Web Developer para la biblioteca de plantillas del equipo.*