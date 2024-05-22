# Chat
## Contenido
* [Introducción](#Introducción)
* [Especificaciones](#Especificaciones)
* [Mejoras](#Mejoras)
* [Manual de usuario](#Manual-de-usuario)
* [Documentación técnica](#Documentación-técnica)

## Introducción
En esta práctica vamos a programar una aplicación Web de Chat, utilizando **Websockets** a través de la biblioteca **Socket.io**. La aplicación permite la comunicación en tiempo real de varios usuarios en un chat general.

![Página principal del chat](https://github.com/koppan21/LTAW-Practicas/blob/main/P3/wiki/c2.png)

## Especificaciones
Se cumplen todas las especificaciones básicas, tanto en el servidor como en front.
* Implementación con **node.js**.
* **Mensaje de bienvenida** al nuevo usuario.
* **Anuncio de conexión y desconexión** a los demás usuarios.
* Uso de **socket.io** y **express**.
* Respuesta individual a los **comandos especiales**.
* **Reenvío** de mensajes a todos los usuarios. 

## Mejoras
* Se ha **mejorado visualmente** la tienda.
* **Sonido** cuando llega un nuevo mensaje.
* Los usuarios tienen **nicknames**.
* Se muestra una lista de los **usuarios conectados**.
* Los **mensajes del servidor** tienen otro formato para diferenciarlos.
* La aplicación es **responsive**.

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
1. La página principal permite al usuario ingresar un apodo. Tras enviar el apodo, el usuario es redirigido a 'chat.html' con el apodo como parámetro de la URL.

![Página principal del chat](https://github.com/koppan21/LTAW-Practicas/blob/main/P3/wiki/c1.png)

2. En la siguiente página el usuario se encuentra en un chat en tiempo real con un mensaje de bienvenida y puede enviar mensajes que serán visibles para todos los usuarios conectados. Se notifica al servidor y a los demás usuarios de la nueva conexión.

![Página principal del chat](https://github.com/koppan21/LTAW-Practicas/blob/main/P3/wiki/c3.png)

3. Hay una serie de comandos especiales que el usuario puede solicitar sin que los demás usuarios lo sepan.

![Página principal del chat](https://github.com/koppan21/LTAW-Practicas/blob/main/P3/wiki/comandos.png)

4. Cuando un usuario se desconecta, se envía un mensaje al chat y al servidor indicando la desconexión de dicho usuario.

![Página principal del chat](https://github.com/koppan21/LTAW-Practicas/blob/main/P3/wiki/disconect.png)


***

## Documentación técnica
Este servidor Node.js combina Express y Socket.io para proporcionar una aplicación de chat en tiempo real. Los usuarios pueden conectarse, establecer un apodo, enviar mensajes y utilizar comandos especiales.
### DEPENDENCIAS
El código comienza importando los módulos necesarios y definiendo sus constantes, además del puesto y una lista donde se guardarán los usuarios conectados:

```ruby
const http = require('http');
const express = require('express');
const socket = require('socket.io');
const colors = require('colors');
const path = require('path');
const bodyParser = require('body-parser');

const PORT = 9090;
const app = express();
const server = http.Server(app);
const io = socket(server);
let users = {};
```

* **http**: Módulo HTTP de Node.js.
* **express:** Framework para manejar rutas y servir archivos estáticos.
* **socket.io:** Biblioteca para la comunicación en tiempo real.
* **colors:** Biblioteca para colorear texto en la consola.
* **path:** Módulo para manejar y transformar rutas de archivos.
* **body-parser:** Middleware para analizar cuerpos de solicitudes HTTP.

### CONFIGURACIÓN DE EXPRESS
Se configura Express para servir archivos estáticos y manejar rutas.

```ruby
// APLICACION WEB
app.use(bodyParser.urlencoded({ extended: true }));
app.get('/', (req, res) => {
  res.sendFile(path.join(__dirname, 'public','nickname.html'));
});
app.use(express.static('public'));
app.post('/set-nickname', (req, res) => {
  const nickname = req.body.nickname;
  res.redirect(`/chat.html?nickname=${nickname}`);
});
```
### CONFIGURACIÓN DE SOCKET.IO
Se manejan eventos de login, conexión, mensajes (comandos especiales, mensajes del servidor y de usuarios) y desconexión.

```ruby
io.on('connect', (socket) => {
  // Login
  socket.on('setNickname', (nickname) => {
    users[socket.id] = nickname;
    io.emit('updateUserList', Object.values(users));
    console.log(`Nuevo usuario conectado: ${nickname}`.green); 
    socket.emit('message', { text: `Bienvenido al chat ${nickname}!`, server: true });
    socket.broadcast.emit('message', { text: `${nickname} se ha unido al chat`, server: true });
  });

  // Mensaje recibido
  socket.on('chatMessage', (msg) => {
    console.log(`${users[socket.id]}: ` + msg.blue);
    if (msg.startsWith('/')) {
      let response;
      switch (msg) {
        case '/help':
          response = `Comandos disponibles:
            <br> - /help: Lista de comandos soportados
            <br> - /list: Número de usuarios conectados
            <br> - /hello: Saludo del servidor
            <br> - /date: Fecha y hora actual`;
          break;
        case '/list':
          response = `Usuarios conectados: ${Object.values(users).length}
            <br> ${Object.values(users)}`;
          break;
        case '/hello':
          response = `Hola ${users[socket.id]}!`;
          break;
        case '/date':
          response = `Fecha y hora actual: ${new Date().toLocaleString()}`;
          break;
        default:
          response = 'Comando no reconocido. Escribe /help para obtener ayuda';
      }
      socket.emit('message', { text: response, server: true });
    } else {
      io.emit('message', { text: `${users[socket.id]}: ${msg}`, server: false });
    };
  });

  // Desconexión
  socket.on('disconnect', () => {
    console.log(`${users[socket.id]} se ha desconectado`.grey);
    socket.broadcast.emit('message', { text: `${users[socket.id]} se ha desconectado`, server: true });
    delete users[socket.id];
    io.emit('updateUserList', Object.values(users));
  });
});
```

### ESTRUCTURA DEL PROYECTO

```ruby
/P3
  |-- chat-server.js
  |-- /public
      |-- nickname.html
      |-- chat.html
      |-- chat-client.js
      |-- (otros archivos estáticos)

```

* **chat-server.js:** Archivo principal del servidor.
* **/public:** Directorio que contiene archivos estáticos como HTML, CSS y JavaScript.
