# Chat
## Introducción
En esta práctica vamos a programar una aplicación Web de Chat, utilizando **Websockets** a través de la biblioteca **Socket.io**. La aplicación permite la comunicación en tiempo real de varios usuarios en un chat general.

![Página principal de Tequila Temptations](https://github.com/koppan21/LTAW-Practicas/blob/main/P1/wiki/tt_1.png)

## Especificaciones
Se cumplen todas las especificaciones básicas, tanto en el servidor como en front.
* Implementación con **node.js**.
* **Mensaje de bienvenida** al nuevo usuario.
* **Anuncio de conexión y desconexión** a los demás usuarios.
* Uso de **socket.io** y **express**.
* Respuesta individual a los **comandos especiales**.
* Reenvío de mensajes a todos los usuarios. 

## Mejoras
* Se ha **mejorado visualmente** la tienda.
* **Sonido** cuando llega un nuevo mensaje.
* Los usuarios tienen **nicknames**.
* Se muestra una lista de los **usuarios conectados**.
* Los **mensajes del servidor** tienen otro formato para diferenciarlos.

***

## Manual de usuario
### REQUISITOS DEL SISTEMA
* Node.js instalado en tu máquina. Puedes descargarlo desde [nodejs.org](https://nodejs.org/).
*npm (Node Package Manager), que se incluye con Node.js.

### INSTALACIÓN
1. **Instalar Node.js.** Asegúrate de tener Node.js instalado en tu máquina. Puedes verificarlo ejecutando `node -v` y `npm -v` en la línea de comandos.
2. **Descargar** la carpeta que contiene la práctica, carpeta P3. En ella se encuentran tanto el servidor como los demás archivos utilizados.
3. **Inicializar** el proyecto e **instalar las dependencias**. Ejecuta los siguientes comandos en tu terminal:

```ruby
npm init -y
npm install express socket.io colors body-parser
```

4. **Ejecución del servidor.** Abre una ventana de comandos en el directorio donde se encuentra el archivo "chat-server.js" e inicia el servidor ejecutando el comando `node chat-server.js`. Deberías ver el mensaje _"Escuchando en puerto: 9090"_.
5. **Accede a la aplicación.** Abre tu navegador web y navega a 'http://localhost:9090', deberías ver la página 'index.html'.
  * Haz clic en el enlace 'Ingresa al chat'.
  * En la siguiente página escribe tu nickname.
  * Puedes empezar a escribir los mensajes.

***

## Documentación técnica


***

## Funcionamiento
