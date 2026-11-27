# Taberna La Cantera

Sitio web estático adaptable para Taberna La Cantera.

## Enlaces del proyecto

- **Repositorio de GitHub (público):** https://github.com/Nilton74/Taberna_La_Cantera
- **Sitio web en GitHub Pages:** https://nilton74.github.io/Taberna_La_Cantera/

## Páginas
- `index.html`: inicio.
- `views/galeria.html`: galería gastronómica con visor de fotografías ampliadas.
- `views/presupuesto.html`: formulario de presupuesto.
- `views/contacto.html`: dirección y mapa.

## Galería interactiva 
- Pulsa una fotografía para ampliarla y ver el nombre y la descripción del plato.
- Usa las flechas ‹ › del visor para cambiar de plato (la navegación es circular).
- Cierra con el botón ×, pulsando fuera de la imagen o con el botón Atrás del navegador.
- Funciona con ratón, teclado (Tab + Intro) y pantallas táctiles.
- No usa JavaScript: cada plato tiene su propio visor en `views/galeria.html` y se muestra con la pseudoclase CSS `:target`. Los estilos están en `css/estilos.css`.

## Ubicación
Calle Vicente Barrantes, 9, 1B, Casco Antiguo, 06002 Badajoz, España.

## Publicación
El proyecto no requiere compilación. Se puede publicar como sitio estático en GitHub Pages subiendo toda la estructura de carpetas, conservando sus nombres y rutas.
