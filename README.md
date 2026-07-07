# Actividad: Primeros Pasos con Node.js y React

**1. ¿Para qué sirve el archivo package.json?**
El `package.json` es el archivo de configuración central de cualquier proyecto de Node.js. Sirve para gestionar las dependencias (las librerías externas que necesita el proyecto), definir scripts de ejecución (como `npm run dev`), y almacenar metadatos del proyecto como su nombre, versión y autor.

**2. ¿Qué diferencia notaron entre ejecutar un archivo directamente con Node.js y levantar el servidor de React?**
Al ejecutar un archivo con `node app.js`, Node actúa como un motor que interpreta y ejecuta el código JavaScript directamente en la consola. En cambio, al levantar el servidor con React/Vite, se inicia un entorno de desarrollo mucho más complejo que prepara el código para el navegador, incluye herramientas de compilación y habilita funcionalidades como el Hot Module Replacement (HMR), que permite ver los cambios en tiempo real sin recargar toda la página.
