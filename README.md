# Contador de votos · Mesa electoral

Aplicación web ligera, responsiva y sin dependencias externas para llevar el registro de votos en una mesa electoral desde el móvil o escritorio.

![Vista previa de la aplicación](./preview.png)

## Características

- **Registro rápido (`+1 VOTO`)**: Añade votos de forma anónima o identificando al votante por nombre/apellidos y DNI, con respuesta háptica en dispositivos compatibles.
- **Detección de duplicados**: Búsqueda en tiempo real (normalizando tildes y mayúsculas) que avisa si una persona o DNI ya consta antes de permitir un segundo registro.
- **Desglose por horas e historial**: Visualiza el total acumulado, la hora del último voto, el conteo por franja horaria y el listado de votos.
- **Exportación a PDF y texto**:
  - **Resumen**: Genera un informe en texto plano y lo copia al portapapeles.
  - **Descargar PDF**: Genera un documento PDF (`%PDF-1.4`) directamente en el navegador, sin librerías externas.
  - **Compartir PDF**: Compatible con la API nativa de compartir en dispositivos móviles (`navigator.share`).
- **Controles de seguridad**: Botón para deshacer el último voto y reinicio con doble confirmación.
- **Tema claro / oscuro**: Adaptable automáticamente al sistema o configurable manualmente desde la cabecera.
- **Privacidad local**: Todos los datos se almacenan exclusivamente en el `localStorage` del dispositivo.

## Tecnologías

- HTML5
- CSS3 (variables CSS, modo claro/oscuro)
- JavaScript Vanilla (sin frameworks ni dependencias)

## Despliegue en Vercel

Este proyecto es 100% estático y no requiere paso de compilación:

1. Sube el repositorio a GitHub.
2. Importa el proyecto en [Vercel](https://vercel.com/new).
3. Selecciona **Other** como framework, deja el comando de build vacío y el directorio de salida en `.`.
4. Pulsa **Deploy**.
