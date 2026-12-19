# Proyecto práctico para Desarrollo II y Programación I - HTML, CSS, Bootstrap y jQuery.

## ¿Qué es Frolly?

Frolly es una hamburguesería al estilo neoyorquino, que apunta a un público juvenil, y se posiciona desde lo tradicional y las raíces neoyorquinas como una marca disruptiva y moderna. Se trata de un website construido a partir de Bootstrap 5 y con integraciones de lógica hechas en JavaScript.

### ¿Cómo está organizado el proyecto?

El proyecto está compuesto por varios documentos HTMLs, el CSS local/personalizado de la marca y la librería de Bootstrap que integramos. Además, cuenta con documentos .js para el funcionamiento de algunas secciones del producto digital.

## ¿Cuál es el objetivo de Frolly?

Esta página está construida para las cátedras de Desarrollo II y Programación I del Instituto ORT, para la entrega final del 2do cuatrimestre de la carrera de Diseño Gráfico Digital.

## ¿Quiénes participan?

* Mauro Ancona.
* Azul Trejomovich.
* Diego Villarroel.

## Pruebas de seguridad

La página sigue siendo estática; Node solo se utiliza para las pruebas de navegador.
Con Node 24.22.1 o superior:

```bash
npm ci
npx playwright install chromium
npm test
```

`npm ci` usa `package-lock.json` y no ejecuta scripts de ciclo de vida de las
dependencias (`ignore-scripts=true`). Por eso Chromium se instala en el paso
explícito de Playwright.

Si Chromium ya está instalado, se puede usar `CHROMIUM_BIN=/ruta/a/chromium npm test`.
La prueba comprueba que nombres, descripciones e imágenes del catálogo no inyecten
HTML o código, y que añadir y quitar productos conserve los totales del carrito.
Las peticiones externas se bloquean en esta prueba para mantenerla local.
