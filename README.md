# FríoPulse — Landing Page

Landing page comercial de **FríoPulse**, sistema IoT B2B de monitorización continua de cámaras frigoríficas y congeladores para restaurantes, hoteles, obradores y comercios de alimentación en Panamá.

Sitio 100 % estático (HTML + Tailwind CSS vía CDN). No requiere build ni dependencias locales.

## Archivos

| Archivo | Descripción |
|---|---|
| `index.html` | Página completa: estructura, estilos, demo interactiva, calculadora, formulario y reporte de ejemplo. |
| `netlify.toml` | Configuración de despliegue y cabeceras de seguridad para Netlify. |
| `README.md` | Este documento. |

## Secciones de `index.html`

El archivo está organizado con comentarios numerados para facilitar futuras iteraciones:

1. **Navbar fija** — navegación responsive, CTA de demo e instalación.
2. **Hero** — dolor del hostelero, propuesta de valor, métricas y mock del panel.
3. **Franja de confianza** — RS485 Modbus RTU, MQTT cifrado, carril DIN, CE, instalación sin taladros.
4. **Comparativa** — FríoPulse frente a sistemas tradicionales.
5. **Cómo funciona** — pasos, diagrama de doble nodo y fiabilidad del hardware.
6. **Instalación** — respuesta a la objeción principal, proceso en 4 pasos, garantías y CTA para agendar revisión.
7. **Demo interactiva** — escenarios de carnes, lácteos y mariscos; simulación de fallo de compresor, puerta abierta, caída de nodo y restablecimiento; notificación móvil y gráfica en vivo.
8. **Precios** — Sistema Dual, nevera adicional, plan flexible y calculadora de cuota.
9. **FAQ** — acordeón de objeciones frecuentes.
10. **Contacto** — formulario validado con confirmación visual.
11. **Footer** — navegación, datos de contacto y nota legal.
12. **Modal de reporte APPCC** — vista previa simulada y descarga de ejemplo en CSV.

## Ver en local

Abre `index.html` en el navegador o sirve la carpeta:

```bash
npx serve .
# o
python -m http.server 8000
```

## Desplegar en Netlify

### Opción A — Desde GitHub (recomendado)

1. Sube esta carpeta a un repositorio de GitHub.
2. Entra en [app.netlify.com](https://app.netlify.com) → **Add new site** → **Import an existing project**.
3. Conecta GitHub y elige el repositorio `friopulse`.
4. Configura:
   - **Build command:** *(vacío)*
   - **Publish directory:** `.`
5. Pulsa **Deploy site**. Netlify leerá `netlify.toml` automáticamente.

### Opción B — Arrastrar y soltar

Entra en [app.netlify.com/drop](https://app.netlify.com/drop) y arrastra esta carpeta.

## Personalización

- **Colores:** Tailwind CSS (paleta `slate` + acentos `cyan` y `emerald`). Los estilos concretos de la demo están en el `<style>` del `<head>`.
- **Datos de contacto:** busca `+507 6000-0000`, `hola@friopulse.com` y `wa.me/50760000000` en `index.html` y sustitúyelos por los reales. Actualmente son valores de ejemplo.
- **Formulario:** la validación y la confirmación visual son locales (bloque *12.5 Formulario de contacto*). No envía datos a ningún backend. Para conectarlo:
  - **Netlify Forms:** añade `name="contacto" data-netlify="true"` al `<form>`, un campo oculto `<input type="hidden" name="form-name" value="contacto">` y sustituye el `setTimeout` por un `fetch('/', { method: 'POST', body: new FormData(form) })`.
  - **Formspree / API propia:** reemplaza el `setTimeout` del script por tu `fetch` al endpoint.
- **Demo interactiva:** los escenarios y umbrales están en el objeto `scenarios` (bloque *12.3 Demo interactiva*). La demo es 100 % local y no envía datos reales.
- **Precios y calculadora:** tarifas en los textos de la sección de precios y en las constantes `FIRST_COMMITTED`, `EXTRA_COMMITTED`, `FIRST_FLEX`, `EXTRA_FLEX` del bloque *12.4*.
- **Reporte APPCC:** los datos de ejemplo están en el HTML del modal y en el CSV del bloque *12.6*.
- **Contacto / WhatsApp:** los enlaces usan el formato `https://wa.me/50760000000`; cambia el número y el mensaje precargado.

## Notas

- La página usa CDNs para Tailwind, Font Awesome, Chart.js e Inter. Para producción se puede compilar Tailwind localmente, pero el objetivo de esta entrega es un único `index.html` listo para Netlify.
- Las cifras de merma (~$1,500) son un ejemplo de cálculo comercial y deben ajustarse a los datos reales de cada mercado.
- FríoPulse es una solución de monitorización y trazabilidad; no sustituye el mantenimiento preventivo ni las obligaciones sanitarias del establecimiento.
