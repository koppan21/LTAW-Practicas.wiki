# Tienda básica
## Contenido
* [Introducción](#Introducción)
* [Especificaciones](#Especificaciones)
* [Mejoras](#Mejoras)
* [Manual de usuario](#Manual-de-usuario)
* [Documentación técnica](#Documentación-técnica)

## Introducción
Esta práctica consiste en la creación de una tienda online, tanto de la parte de servidor como de front. La temática escogida es una tienda de bebidas alcohólicas denominada _"Tequila Temptation"_, con tres productos destacados junto a su propia página de contenido.

![Página principal de Tequila Temptations](https://github.com/koppan21/LTAW-Practicas/blob/main/P1/wiki/tt_1.png)

## Especificaciones
Se cumplen todas las especificaciones básicas, tanto en el servidor como en front.
### SERVIDOR
* Implementación con **node.js**.
* Uso de los módulos **http** y **fs**.
* Servidor **tienda.js** en **P1**.
* Escucha en puerto **9090**.
* **Página html de error** para recursos no disponibles.
### FRONT-END
* Páginas **estáticas**.
* **Página principal** con 3 productos con su imagen y enlace.
* Páginas para **cada producto**.
* **Enlace** a página principal.

## Mejoras
* Se ha mejorado visualmente la tienda.
* Efectos cuando se posiciona el ratón sobre las imágenes de la página principal.
* El enlace a la página principal es la imagen del logo de la tienda.

***

## Manual de usuario
Este manual proporciona instrucciones básicas para entender, instalar y ejecutar el código proporcionado. El servidor se encarga de servir archivos estáticos desde un directorio, manejando solicitudes HTTP y respondiendo con el contenido apropiado o errores en caso de problemas.
### REQUISITOS DEL SISTEMA
* Node.js instalado en tu máquina. Puedes descargarlo e instalarlo desde [nodejs.org](https://nodejs.org/).
### INSTALACIÓN Y CONFIGURACIÓN INICIAL
1. **Instalar Node.js**. Asegúrate de tener Node.js instalado en tu máquina. Puedes verificarlo ejecutando `node -v` y `npm -v` en la línea de comandos.
2. **Descargar** la carpeta que contiene la práctica, carpeta **P1**. En ella se encuentran tanto el servidor como los archivos estáticos e imágenes necesarias.
3. **Ejecución del servidor**. Abre una ventana de comandos en el directorio donde se encuentra el archivo "tienda.js" e inicia el servidor ejecutando el comando `node tienda.js` Deberías ver el mensaje _"Servidor de Tequila Temptations activado!. Escuchando en puerto: 9090"_.
4. **Accede a la aplicación**. Abre tu navegador web y navega a http://localhost:9090. Si todo está configurado correctamente, deberías ver el contenido de index.html.

### USO DE LA APLICACIÓN
1. Al ingresar a la aplicación se ve la página principal:

![Página principal de Tequila Temptations](https://github.com/koppan21/LTAW-Practicas/blob/main/P1/wiki/tt_1.png)

2. En ella tenemos tres productos con un enlace a su respectiva página:

![Productos](https://github.com/koppan21/LTAW-Practicas/blob/main/P1/wiki/tt_2.png)
![Producto 1](https://github.com/koppan21/LTAW-Practicas/blob/main/P1/wiki/tt_3.png)

3. En caso de solicitarse algún recurso no disponible se lanza la siguiente página de error y se avisa al servidor:

![Error 404](https://github.com/koppan21/LTAW-Practicas/blob/main/P1/wiki/error.png)
![Error 404](https://github.com/koppan21/LTAW-Practicas/blob/main/P1/wiki/error_server.png)

Aquí tenemos un pequeño gif con su funcionamiento:

![Funcionamiento de la aplicación](https://github.com/koppan21/LTAW-Practicas/blob/main/P1/wiki/tt.gif)

***

## Documentación técnica
### IMPORTACIÓN DE MÓDULOS
El código comienza importando los módulos necesarios:
```ruby
const http = require('http');
const fs = require('fs');
const path = require('path');
```

* http: Para crear el servidor HTTP.
* fs: Para interactuar con el sistema de archivos.
* path: Para manejar y transformar rutas de archivos.
### CONFIGURACIÓN DEL PUERTO
    const PUERTO = 9090;
El servidor escuchará en el puerto 9090.
### CREACIÓN DEL SERVIDOR Y MANEJO DE SOLICITUDES
El servidor se crea utilizando `http.createServer`, y maneja las solicitudes de la siguiente manera:
#### 1. Determinación del Archivo Solicitado

```ruby
const url = req.url === '/' ? '/index.html' : req.url;
const filePath = path.join(__dirname, url);
const extname = String(path.extname(filePath)).toLowerCase();
```

* Si la solicitud es para la raíz (**'/'**), se sirve **'index.html'**.
* Se construye la ruta completa del archivo solicitado.
#### 2. Definición de Tipos MIME

```ruby
const mimeTypes = {
  '.html': 'text/html',
  '.js'  : 'text/javascript',
  '.css' : 'text/css',
  '.json': 'application/json',
  '.png' : 'image/png',
  '.jpg' : 'image/jpg',
  'jpeg' : 'image/jpeg',
  '.gif' : 'image/gif',
  '.ico' : 'image/ico',
};
```

#### 3. Lectura y Respuesta con el Archivo Solicitado

```ruby
fs.readFile(filePath, (error, data) => {
  if (error) {
    if (error.code === 'ENOENT') {
      fs.readFile('error404.html', (error, data) => {
        const contentType = mimeTypes['.html'];
        res.writeHead(404, { 'Content-Type': contentType });
        res.end(data);
        console.log("ERROR 404");
      });
    } else {
      res.writeHead(500);
      res.end(`Error: ${error.code}`);
      console.log("ERROR 500");
      console.log(error.message);
    }
    return;
  }
  
  const contentType = mimeTypes[extname] || 'application/octet-stream';
  res.writeHead(200, { 'Content-Type': contentType });
  res.end(data, 'utf-8');
});
```

### INICIO DEL SERVIDOR
Finalmente, el servidor se pone a escuchar en el puerto especificado:
```ruby
server.listen(PUERTO);
console.log("Servidor de Tequila Temptations activado!. Escuchando en puerto: " + PUERTO);
```

***
