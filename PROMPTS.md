# Uso de inteligencia artificial

## Prompt 1: Menú móvil con CSS puro

- **Objetivo:** recordar cómo mostrar y ocultar el menú móvil utilizando CSS puro.
- **Prompt:** «Como hago esto mismo pero con css puro:» (acompañado del código del menú en Tailwind; no se dispone de la transcripción íntegra).
- **Técnica aplicada:** contexto, tarea y restricción de utilizar CSS puro.
- **Respuesta de la IA:** explicó el uso de un checkbox, un label, la pseudoclase `:checked` y el combinador de hermanos `~` para controlar la navegación.
- **Qué conservé o cambié y por qué:** conservé el selector `#menu:checked ~ .navbar` con `display: flex;` y lo integré en los estilos del menú para mostrar la navegación cuando el checkbox está marcado.

## Reflexión

La consulta declarada me sirvió para recordar la sintaxis de CSS. El selector permite seleccionar la navegación que aparece después del checkbox cuando este está marcado. No tengo un ejemplo confirmado de una respuesta incorrecta de la IA en esta consulta.

## Uso de IA en la documentación

Utilicé ChatGPT para redactar README.md y PROMPTS.md a partir de mi proyecto y los requisitos de la prueba. No se modificó el código del proyecto durante esta tarea.

Solo se documenta la consulta de desarrollo declarada por el autor; no se inventan prompts para alcanzar el mínimo del Plus B.
