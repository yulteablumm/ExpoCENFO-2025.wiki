**Requisitos previos**   
- Dispositivo ESP32 con WiFi.
   - Navegador moderno compatible con HTML5 y JavaScript.
   - ESP32 DevKit
   - NeoPixel RGB LED
   - Plataforma PlatformIO o Arduino IDE configurada
   - Acceso a API de OpenRouter con modelo habilitado
   - Conexión a la red local donde el ESP32 está operativo.

## Instrucciones de Implementación

1. Subir contenido del frontend a `/data` usando SPIFFS (PlatformIO).
2. Configurar credenciales WiFi y API key directamente en el código.
3. Subir archivos de data a la placa ESP32. Aqui una pequeña guia de como hacerlo:
   - Selecciona el archivo.
       
       <img width="50%" height="80%" alt="image" src="https://github.com/user-attachments/assets/23e6cec1-f168-4805-a735-ea8d8981a609" />
   - Ve a platform.io.
       
       <img width="40%" height="50%" alt="image" src="https://github.com/user-attachments/assets/956e657c-991e-4ec5-8798-9cf6d600cd1c" />
       
   - Expande la carpeta del ideaboard, y la carpeta que dice Platform.
       
       <img width="40%" height="50%" alt="image" src="https://github.com/user-attachments/assets/3d89c455-2e23-487b-bce3-7e003a4e98ed" />
   - Selecciona la opcion 'Upload Filesystem Image'
       
       <img width="50%" height="80%" alt="image" src="https://github.com/user-attachments/assets/de9c1733-8ea7-44fb-8490-ea04670a588c" />

   - Y sigues los pasos anteriores con los demas archivos de data, seleccionas el archivo y lo subes a la placa...
4. Compilar y flashear el firmware en el ESP32.
5. Acceder vía navegador a `http://esp32.local` o IP local.
6. Interactuar seleccionando el perfil y escribiendo preguntas en el asistente.

---

## Instrucciones de Uso

1. Encender el ESP32 con los archivos del proyecto cargados vía SPIFFS.
2. Acceder desde el navegador web a `http://[IP_DEL_ESP32]` o `http://esp32.local` si se usa mDNS.
3. Seleccionar el perfil deseado: “Docente” o “Estudiante”.
4. Elegir una pregunta sugerida o escribir una nueva.
5. Hacer clic en “Preguntar”.
6. Esperar la respuesta generada por el motor de IA.
   
---
