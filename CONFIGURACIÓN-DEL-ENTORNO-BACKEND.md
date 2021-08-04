1. Crear proyecto DicachaloScrumBoard en github, agregar la rama dev y clonarlo en la carpeta Proyectos
2. Dentro de la carpeta del computador DicachaloScrumBoard, crear las subcarpetas frontend y backend
3. Crear el archivo .gitignore para que no se suba a github las carpetas y archivos que no son necesarios subir. Para comenzar, añadir las siguientes subcarpetas:

`/backend/node_modules`

`/frontend/node_modules`

4. Ubicarnos en la cmd de Windows en la carpeta backend y ejecutar para inicializar el proyecto:

`npm init`

Posteriormente va ha solicitar unas configuraciones iniciales que pueden quedar de la siguiente manera:

![Configuración npm init](https://i.ibb.co/YXg5Bw1/1.png)

Esto crea un archivo `package.json` con la información que hemos introducido.

5. Instalar las librerías necesarias para el backend. Para ello ejecutar la siguiente instrucción en la consola cmd:

`npm i express mongoose cors jsonwebtoken bcrypt moment connect-multiparty dotenv --save`
