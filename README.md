# Contador universal · Contador de votos

Aplicación web ligera y responsiva para contabilizar votos, asistentes, ventas y otros elementos desde el móvil o el escritorio.

## Vista de ejemplo

![Vista previa de la aplicación](./preview.png)

La imagen anterior es un ejemplo de una interfaz de contador de votos para las elecciones. El número mostrado corresponde a los votos registrados en una mesa electoral ficticia; no contiene datos reales.

## Archivos principales

- [`Contador de votos.html`](./Contador%20de%20votos.html): versión dedicada a un colegio electoral y una mesa. Permite registrar nombre y DNI opcionales, detectar posibles duplicados, deshacer el último voto y reiniciar el contador.
- [`index.html`](./index.html): versión universal configurable con los campos «Qué estás contando» y «Lugar o categoría». Aunque puede usarse para otros conteos, también incluye la lógica y la nomenclatura necesarias para funcionar como contador de votos.

## Características

- **Registro rápido (`+1 VOTO`)**: Añade votos de forma anónima o identificando al votante por nombre/apellidos y DNI en la versión electoral.
- **Detección de duplicados**: Búsqueda en tiempo real (normalizando tildes y mayúsculas) que avisa si una persona o DNI ya consta antes de permitir un segundo registro.
- **Desglose por horas e historial**: Visualiza el total acumulado, la hora del último voto, el conteo por franja horaria y el listado de votos.
- **Exportación a PDF y texto**:
  - **Resumen**: Genera un informe en texto plano y lo muestra para copiar.
  - **Descargar PDF**: La versión electoral permite generar un documento PDF directamente en el navegador y guardarlo mediante la integración disponible.
  - **Compartir PDF**: Compatible con la API nativa de compartir en dispositivos móviles (`navigator.share`).
- **Controles de seguridad**: Botón para deshacer el último voto y reinicio con doble confirmación.
- **Privacidad local**: Los datos se almacenan en el `localStorage` del dispositivo. La versión universal puede configurarse opcionalmente con Firebase para usar almacenamiento remoto.

## Tecnologías

- HTML5
- CSS3 con variables CSS
- JavaScript Vanilla
- Tema claro/oscuro disponible en la versión universal
- Firebase opcional para sincronización remota en la versión universal


