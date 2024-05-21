# Tienda básica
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
* Enlace a página principal.

## Mejoras
* Se ha mejorado visualmente la tienda.
* Efectos cuando se posiciona el ratón sobre las imágenes de la página principal.

## Manual de usuario
Este manual proporciona instrucciones básicas para entender, instalar y ejecutar el código proporcionado. El servidor se encarga de servir archivos estáticos desde un directorio, manejando solicitudes HTTP y respondiendo con el contenido apropiado o errores en caso de problemas.
### REQUISITOS DEL SISTEMA
* Node.js instalado en tu máquina. Puedes descargarlo e instalarlo desde [nodejs.org](https://nodejs.org/).
### INSTALACIÓN Y CONFIGURACIÓN INICIAL
1. **Instalar Node.js**. Asegúrate de tener Node.js instalado en tu máquina. Puedes verificarlo ejecutando node -v y npm -v en la línea de comandos.
2. **Descargar** la carpeta que contiene la práctica, carpeta **P1**. En ella se encuentran tanto el servidor como los archivos estáticos e imágenes necesarias.
3. **Ejecución del servidor**. Abre una ventana de comandos en el directorio donde se encuentra el archivo "tienda.js" e inicia el servidor ejecutando el siguiente comando:
`node tienda.js`
Deberías ver el mensaje _"Servidor de Tequila Temptations activado!. Escuchando en puerto: 9090"_.
4. **Accede a la aplicación**. Abre tu navegador web y navega a http://localhost:9090. Si todo está configurado correctamente, deberías ver el contenido de index.html.
