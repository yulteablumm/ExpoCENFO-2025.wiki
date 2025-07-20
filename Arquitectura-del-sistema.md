Descripción general:
El sistema se compone de tres capas principales:
- Interfaz de usuario: Aplicación web dividida en dos modos: Docente y Estudiante.
- Nodo central de procesamiento: ESP32 actúa como servidor web, controlador físico y gestor de peticiones hacia la API.
- Servicios externos: LLM Gemini como motor de procesamiento de lenguaje.

Flujo de información:
- El usuario interactúa con la interfaz web (en el navegador).
- La solicitud se envía al ESP32 o directamente a la API desde la web.
- La API responde con un mensaje generado.
- El ESP32 lo visualiza en pantalla OLED, enciende LEDs o reproduce audio.
- La interfaz web muestra la respuesta textual y visual según el modo activo.
