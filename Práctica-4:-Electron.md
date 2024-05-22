# Home Chat
## Contenido
* [Introducción](#Introducción)
* [Especificaciones](#Especificaciones)
* [Mejoras](#Mejoras)
* [Manual de usuario](#Manual-de-usuario)
* [Documentación técnica](#Documentación-técnica)

## Introducción
En esta práctica vamos a convertir el servidor de chat de la práctica 3 en una aplicación nativa.

![Servidor en Electron](https://github.com/koppan21/LTAW-Practicas/blob/main/P4/wiki/h1.png)

## Especificaciones
Se cumplen todas las especificaciones básicas:
* **Información de versiones** de Node, Electron y Chrome.
* **URL** de la aplicación de chat.
* **Mensajes** que llegan al servidor.
* **Botón de pruebas** para enviar un mensaje a todos los clientes conectados.

## Mejoras
* **QR** con la URL.
* Se ha mejorado **visualmente** el servidor.

***

## Manual de usuario
El servidor combina la aplicación de chat basada en web (creada en la práctica anterior) con capacidades de servidor local utilizando Electron.
### REQUISITOS DEL SISTEMA
* Node.js instalado en tu máquina. Puedes descargarlo desde [nodejs.org](https://nodejs.org/).
* Conexión a Internet para acceder a la funcionalidad del chat.

### INSTALACIÓN
1. **Descargar** la carpeta que contiene la práctica, carpeta P4. En ella se encuentran tanto el servidor como los demás archivos utilizados.
2. **Instalar las dependencias**. Puedes ejecutar el siguiente comandos en tu terminal:
```ruby
npm install
```
3. **Ejecución del servidor.** Abre una ventana de comandos en el directorio donde se encuentra el archivo "main.js" e inicia el servidor ejecutando el comando `npm start
`. La ventana del servidor se abrirá automáticamente.
5. **Accede a la aplicación de chat.** Abre tu navegador web y navega a la URL marcada en el servidor o escanea el código QR.

### USO DE LA APLICACIÓN
No se han implementado nuevas interacciones desde la versión anterior. Aquí un pequeño resumen del funcionamiento:
1. **Ingreso al Chat:** Cuando la aplicación se inicia, se le solicitará que ingrese un apodo en la página web que se abre automáticamente. Ingrese su apodo y presione Enter o haga clic en el botón "Unirse al chat"
2. **Enviar Mensajes:** Una vez que haya ingresado al chat, puede enviar mensajes en el campo de entrada en la parte inferior de la ventana del chat. Escriba su mensaje y presione Enter o el botón para enviarlo.
3. **Comandos de Chat:** Puede utilizar ciertos comandos precedidos por "/" para realizar acciones específicas, como ver la lista de usuarios conectados, obtener ayuda, etc. (por ejemplo, /help, /list, /hello, /date).
4. **Mensajes del servidor:** Los mensajes en gris provienen del servidor.
5. **Desconexión:** Para salir del chat, simplemente cierre la ventana de la aplicación.

### SERVIDOR
* Muestra la información de versiones y el número de clientes.

![Servidor en Electron](https://github.com/koppan21/LTAW-Practicas/blob/main/P4/wiki/h2.png)

* Muestra las solicitudes de comandos especiales, mensajes de conexión, desconexión y de clientes.

![Servidor en Electron](https://github.com/koppan21/LTAW-Practicas/blob/main/P4/wiki/h3.png)
![Servidor en Electron](https://github.com/koppan21/LTAW-Practicas/blob/main/P4/wiki/h4.png)

***

## Documentación técnica
### DEPENDENCIAS
La aplicación utiliza las siguientes tecnologías principales:
* **Electron**: Para crear la aplicación de escritorio multiplataforma.
* **Express.js**: Para el manejo de solicitudes HTTP y la creación del servidor web local.
* **Socket.io**: Para la comunicación en tiempo real entre el cliente y el servidor.
* **Qrcode**: Para generar códigos QR que facilitan el acceso al servidor local desde dispositivos móviles.

```ruby
const { app, BrowserWindow, ipcMain } = require('electron');
const path = require('path');
const http = require('http');
const express = require('express');
const socket = require('socket.io');
const colors = require('colors');
const bodyParser = require('body-parser');
const qrcode = require('qrcode');
const ip = require('ip');
```

### ELECTRON
El código fuente proporcionado incluye un servidor local que aloja la aplicación web de chat y facilita la comunicación en tiempo real entre los usuarios. Además, se utiliza IPC (Inter-Process Communication) para la comunicación entre los procesos del navegador y el proceso principal de Electron.

* **Creación de la ventana principal:** Cuando el evento 'ready' es emitido por Electron, se ejecuta una función. Esta función crea una ventana principal utilizando la clase BrowserWindow. Esta ventana tiene ciertas características, como su tamaño (width y height) y la ocultación automática de la barra de menú. 

```ruby
// ELECTRON
console.log("Arrancando electron...");

let win = null;

app.on('ready', () => {
  console.log("Evento Ready!");

  win = new BrowserWindow({
    width: 800,
    height: 700,
    autoHideMenuBar: true,
    webPreferences: {
      nodeIntegration: true,
      contextIsolation: false
    }
  });
```

* **Carga de contenido:** La ventana creada carga un archivo HTML llamado "index.html" utilizando el método loadFile(). Esto establece el contenido inicial de la ventana.

```ruby
  win.loadFile("index.html");
```

* **Evento 'ready-to-show':** Una vez que la ventana está lista para mostrarse, se ejecuta otra función. En esta función, se recopila información sobre el servidor local, como la versión de Node.js, la versión de Electron, la versión de Chrome, la dirección IP local y el puerto utilizado. Esta información se envía a la ventana principal utilizando el método webContents.send(). Además, se genera un código QR que contiene la URL del servidor local. Este código QR se envía también a la ventana principal para que los usuarios puedan escanearlo y acceder al servidor desde dispositivos móviles.

```ruby
  win.on('ready-to-show', () => {
    const serverInfo = {
      nodeVersion: process.versions.node,
      electronVersion: process.versions.electron,
      chromeVersion: process.versions.chrome,
      localIP: getLocalIPAddress(),
      port: PORT,
    };
    win.webContents.send('connectionInformation', serverInfo);
    
    const urlToQR = `http://${ip.address()}:${PORT}/`;
    qrcode.toDataURL(urlToQR, (err, qrCodeData) => {
      if (err) {
        console.error('Error al generar el QR:', err);
      } else {
        win.webContents.send('qrCodeData', qrCodeData);
      };
    });
  });
});
```
* **Manejo de eventos IPC:** La sección también incluye el manejo de ciertos eventos IPC (Inter-Process Communication) utilizando el objeto ipcMain. Estos eventos permiten la comunicación entre el proceso principal de Electron y el proceso de renderizado. Por ejemplo, el evento 'get-server-info' devuelve información sobre el servidor al proceso de renderizado, mientras que el evento 'test' envía un mensaje a través de Socket.io y también lo muestra en la ventana principal.

```ruby
ipcMain.handle('get-server-info', (event) => {
  const serverInfo = {
    nodeVersion: process.versions.node,
    electronVersion: process.versions.electron,
    chromeVersion: process.versions.chrome,
    localIP: getLocalIPAddress(),
    port: PORT,
  };
  return serverInfo;
});

ipcMain.handle('test', (event, msg) => {
  console.log(msg);
  io.emit('message', { text: msg, server: true } );
  win.webContents.send('message', { text: msg, server: true } );
});
```

### ESTRUCTURA DEL PROYECTO
```ruby
P4/
├── node_modules/
├── package.json
├── package-lock.json
├── main.js
├── index.html
├── index.js
├── index.css
├── public/
│   ├── index.html
│   ├── chat.html
│   └── nickname.html
│   └── style.css
│   └── otros archivos estáticos
```