Vue (pronunciado / vjuː /, como ver) es un marco progresivo para construir interfaces de usuario.
A diferencia de otros marcos monolíticos, Vue está diseñado desde cero para ser adoptable incrementalmente.
La biblioteca central está enfocada solo en la capa de visualización, y es fácil de seleccionar e integrar con otras bibliotecas o proyectos existentes. Por otro lado, Vue también es perfectamente capaz de impulsar sofisticadas aplicaciones de una sola página cuando se utiliza en combinación con herramientas modernas y bibliotecas de soporte.

Para instalar Vue.js es recomendado tener npm primero de la siguiente manera:
`sudo npm install`

Luego procedemos a instalar Vue con npm de la siguiente manera:

`$ sudo npm install vue`

Con Vue.js podemos crear proyectos de diferentes tipos. 
Para la forma sencilla basta con ejecutar:

`vue init simple nombre-del-proyecto`

Primero indicamos el comando que queremos ejecutar (init) luego el tipo de plantilla (simple) y después el nombre del proyecto.
En la carpeta de nuestro proyecto generado por vue init tenemos un solo archivo llamado index.html. Este archivo es una plantilla que contiene un enlace al CDN de Vue.js dentro de una etiqueta script . Además de esto la plantilla tiene un ejemplo sencillo de Vue.js y una instancia de Vue al final del archivo dentro de otra etiqueta script.

Existe otra plantilla de Vue llamada Webpack y una serie de modulos de webpack como vue-loader, el cuál nos va a permitir utilizar componentes de Vue en un solo archivo.

`$ vue init webpack-simple my-proyect`

Webpack agrega un par de cosas, tenemos el archivo index.html, pero está vez el div con el id app se encuentra vacío. Este div contendrá nuestra aplicación. 
También incluimos un archivo de JavaScript llamado main.js que va a contener todo el código de nuestra aplicación y las dependencias. 
El archivo package.json contiene la información sobre el proyecto, algunos scripts que podemos ejecutar en la terminal, las dependencias del proyecto y las dependencias de desarrollo.


