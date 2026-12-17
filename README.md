# Kelly

Landing page interactiva para conseguir clientes de desarrollo web y automatización.

## Qué hace
- Kelly (asistente) guía al visitante con una pregunta a la vez.
- Muestra un **boceto en vivo** de la idea del cliente mientras responde.
- Al final genera un **resumen** y un botón para enviar la solicitud por **WhatsApp**.

## Configuración rápida
Edita estas constantes en `index.html` (sección `<script>`):

```js
const WHATSAPP_NUMBER = "573138853567"; // formato internacional, sin +
const CITY = "Colombia"; // cambia por tu ciudad
```

## Ejecutar en local
Solo abre `index.html` en tu navegador (doble clic).

## Publicar con GitHub Pages
1. Sube este repositorio a GitHub.
2. En GitHub: **Settings → Pages**.
3. En *Build and deployment*, selecciona:
   - Source: **Deploy from a branch**
   - Branch: **main** / carpeta **/(root)**
4. Guarda y espera el enlace público.

## Nota de privacidad
Esta página no usa backend ni guarda datos en una base de datos. La información solo se envía si el usuario hace clic en el botón de WhatsApp.
