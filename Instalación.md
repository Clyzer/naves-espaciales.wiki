
## Requisitos previos

* postgreSQL
  https://www.postgresql.org/download/
* nodejs
  https://nodejs.org/en/download/
* react
  ```sh
  npm install react@latest -g
  ```
* express
  ```sh
  npm install express@latest -g
  ```

## Instalación
> ![](https://github.com/Clyzer/naves-espaciales/blob/master/frontend/public/images/capturabasededatos.png?raw=true)
1. Clonar el repositorio en tu IDE favorito o con la consola
   ```sh
   git clone https://github.com/Clyzer/naves-espaciales.git
   ```
2. Revisar que los datos de ingreso a la base de datos sean correctos en "/backend/db.js" (la imagen de arriba)
    - En caso de que no sea así cambialos a los tuyos, no hace falta crear ningún schema o tabla, 
      el usuario tiene que tener todos los privilegios en la base de datos.
3. Instalar paquetes desde NPM
   ```sh
   npm install
   ```
4. Inicia la aplicación mediante
   ```sh
   npm run start
   ```
5. Abre tu navegador y navega a "http://localhost:3000"