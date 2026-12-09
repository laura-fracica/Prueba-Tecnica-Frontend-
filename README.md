# Valhalla

### Soluciones inteligentes para hacer crecer tu negocio en línea.

Valhalla es una landing page enfocada en ofrecer servicios de auditoría de software. Su propósito es ayudar a empresas, startups y equipos de tecnología a identificar errores, detectar vulnerabilidades y mejorar la calidad de sus aplicaciones.

El proyecto cuenta con una interfaz moderna, minimalista y adaptable a diferentes dispositivos, utilizando una estética oscura con detalles en verde lima.

---

## Características

- **Diseño moderno:** interfaz visual oscura con detalles en verde lima.
- **Navegación:** menú con enlaces a las diferentes secciones.
- **Sección Nosotros:** presentación de los servicios de auditoría de software.
- **Servicios:** información sobre publicación, analítica y acompañamiento.
- **Preguntas frecuentes:** sección interactiva utilizando HTML `<details>` y `<summary>`.
- **Newsletter:** formularios para suscripción por correo electrónico.
- **Testimonios:** tarjetas con fotografías y opiniones de clientes.
- **Diseño responsive:** adaptación a computadores, tablets y celulares.

## Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| HTML5 | Estructura y contenido de la página. |
| CSS3 | Diseño, estilos, animaciones y responsive. |
| Google Fonts | Tipografía Inter. |
| Material Symbols | Iconografía de la interfaz. |

## Sistema de diseño

El proyecto utiliza un sistema de diseño basado en variables CSS (Design Tokens).

### Paleta de colores

| Token | Valor | Uso |
|---|---|---|
| `--color-bg` | `#0D121C` | Fondo general. |
| `--color-surface` | `#1C2333` | Tarjetas de testimonios. |
| `--color-footer` | `#1E293B` | Pie de página. |
| `--color-accent` | `#D6F98A` | Botones, iconos y etiquetas. |
| `--color-text` | `#FFFFFF` | Títulos y texto principal. |
| `--color-muted` | `#8A93A6` | Párrafos secundarios. |
| `--color-on-accent` | `#0D121C` | Texto sobre fondo lima. |
| `--color-error` | `#FF6B6B` | Estados de error. |

### Tipografía

- Familia: Inter.
- Pesos: 400, 500, 600 y 700.

### Bordes

- Radio píldora: `999px`.
- Radio de tarjetas e imágenes: `24px`.

## Estructura del proyecto

```text
Valhalla/
│
├── index.html
│
├── css/
│   └── styles.css
│
├── assets/
│   └── img/
│       ├── chicaprogramando.jpeg
│       ├── amelia.jpeg
│       ├── jacobo.jpeg
│       └── mariana.jpeg
│
└── README.md
```

## Instalación y ejecución

No necesitas instalar dependencias para ejecutar el proyecto.

1. Clona el repositorio:

```bash
git clone URL_DEL_REPOSITORIO
```

2. Ingresa a la carpeta:

```bash
cd Valhalla
```

3. Abre el archivo `index.html` en tu navegador.

También puedes utilizar la extensión **Live Server** de Visual Studio Code para visualizar los cambios en tiempo real.

##  Diseño adaptable

Valhalla utiliza Media Queries de CSS para adaptar su presentación a diferentes tamaños de pantalla:

- Computadores: distribución en varias columnas.
- Tablets: reorganización de las secciones.
- Celulares: contenido organizado en una sola columna.

##  Autora

**Laura Vanesa Fracica Sarmiento**

Proyecto desarrollado como práctica de diseño y desarrollo web frontend.

---

© 2026 Valhalla. Todos los derechos reservados.
