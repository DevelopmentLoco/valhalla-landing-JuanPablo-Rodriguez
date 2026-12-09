# Valhalla Landing Page

- **Nombre completo:** Juan Pablo Rodríguez Zapata
- **Clan:** [Completar]
- **Cohorte:** [Completar]

## Enlaces

- [Repositorio en GitHub](https://github.com/DevelopmentLoco/valhalla-landing-JuanPablo-Rodriguez)
- [GitHub Pages (pendiente de confirmar publicación)](https://developmentloco.github.io/valhalla-landing-JuanPablo-Rodriguez/)

## Capturas

- Móvil (375 px): pendiente de adjuntar.
- Escritorio (1440 px): pendiente de adjuntar.
- Validador W3C: pendiente de realizar y adjuntar.

## Decisiones técnicas

1. Utilicé las etiquetas `header`, `nav`, `main`, `section` y `footer` para organizar el contenido según su función y facilitar la lectura del HTML.
2. Utilicé Grid en las secciones Nosotros y Servicios para distribuir el contenido en una columna en móviles y dos columnas desde `md`. También utilicé Flexbox para organizar los elementos del menú y los formularios.
3. Implementé el menú móvil con un checkbox, un label y el selector `#menu:checked ~ .navbar` para mostrar u ocultar la navegación sin escribir JavaScript propio.

## Plus realizados

- **Plus A:** No completado. Utilicé Tailwind CSS v4 mediante CDN en varias secciones para facilitar la maquetación responsive, pero no implementé la sección de precios solicitada con Tailwind v3 o Bootstrap 5.3.
- **Plus B:** Documenté las consultas a la IA en [PROMPTS.md](./PROMPTS.md). No se acredita el mínimo de tres prompts con la consulta declarada.

## Declaración de uso de IA

Sí. Consulté la sintaxis del selector CSS para el menú móvil. También utilicé IA para redactar esta documentación. El detalle se encuentra en [PROMPTS.md](./PROMPTS.md).

## Retos encontrados y cómo los resolví

- **Menú móvil:** utilicé un checkbox para controlar la visibilidad de la navegación y una media query para mostrarla horizontalmente desde 1024 px.
- **Diseño responsive:** organicé los formularios en columnas en móvil y en filas en pantallas más grandes.
- **Carrusel de testimonios:** utilicé botones de radio, `peer-checked` y desplazamientos horizontales para mostrar las tarjetas sin escribir JavaScript propio.
