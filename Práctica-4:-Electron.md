# Home Chat
## Introducción
En esta práctica vamos a convertir el servidor de chat de la práctica 3 en una aplicación nativa.

![Página principal del chat](https://github.com/koppan21/LTAW-Practicas/blob/main/P3/wiki/c2.png)

## Especificaciones
Se cumplen todas las especificaciones básicas:
* **Información de versiones** de Node, Electron y Chrome.
* **URL** de la aplicación de chat.
* **Mensajes** que llegan al servidor.
* **Botón de pruebas** para enviar un mensaje a todos los clientes conectados.

## Mejoras
* QR con la URL.

***

## Manual de usuario
### REQUISITOS DEL SISTEMA
* Node.js instalado en tu máquina. Puedes descargarlo desde [nodejs.org](https://nodejs.org/).
* npm (Node Package Manager), que se incluye con Node.js.

### INSTALACIÓN
1. **Instalar Node.js.** Asegúrate de tener Node.js instalado en tu máquina. Puedes verificarlo ejecutando `node -v` y `npm -v` en la línea de comandos.
2. **Descargar** la carpeta que contiene la práctica, carpeta P3. En ella se encuentran tanto el servidor como los demás archivos utilizados.
3. **Inicializar** el proyecto e **instalar las dependencias**. Ejecuta los siguientes comandos en tu terminal:
```ruby
npm init -y
npm install express socket.io colors body-parser
```
4. **Ejecución del servidor.** Abre una ventana de comandos en el directorio donde se encuentra el archivo "chat-server.js" e inicia el servidor ejecutando el comando `node chat-server.js`. Deberías ver el mensaje _"Escuchando en puerto: 9090"_.
5. **Accede a la aplicación.** Abre tu navegador web y navega a http://localhost:9090, deberías ver la página principal del chat.

### USO DE LA APLICACIÓN



***

## Documentación técnica

### DEPENDENCIAS



### ESTRUCTURA DEL PROYECTO