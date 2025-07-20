**Descripción general:**
El sistema se compone de tres capas principales:
- Interfaz de usuario: Aplicación web dividida en dos modos: Docente y Estudiante.
- Nodo central de procesamiento: ESP32 actúa como servidor web, controlador físico y gestor de peticiones hacia la API.
- Servicios externos: LLM Gemini como motor de procesamiento de lenguaje.

**Flujo de información:**
- El usuario interactúa con la interfaz web (en el navegador).
- La solicitud se envía al ESP32 o directamente a la API desde la web.
- La API responde con un mensaje generado.
- El ESP32 lo visualiza en pantalla OLED, enciende LEDs o reproduce audio.
- La interfaz web muestra la respuesta textual y visual según el modo activo.

**Hardware utilizado:**
- ESP32 DevKit v1.
- LED integrado (pin 2).
- Botón físico de entrada.
- Pantalla OLED (opcional).
- Estructura física en acrílico para presentación.
- Fuente de alimentación USB o batería recargable.

**Software y bibliotecas:**
- Visual Studio Code con extensión PlatformIO.
- Arduino Framework para ESP32.
- Librerías utilizadas:
- ESPAsyncWebServer
- SPIFFS
- WiFi
- HTTPClient
- ArduinoJson
- AsyncTCP
- NeoPixel
- Adafruit OLED (opcional)

**Configuración principal:**
- Archivo platformio.ini con dependencias configuradas.
- Carpeta data/ con archivos HTML, CSS y JS para el servidor web SPIFFS.
- Carpeta src/ con lógica principal en C++.
