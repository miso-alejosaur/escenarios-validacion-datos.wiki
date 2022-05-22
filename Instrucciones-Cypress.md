# Pruebas con Cypress

Se utilizó la versión **4.44.0** de Ghost desde su versión dockerizada visible desde el puerto 3002 (http://localhost:3002/ghost).

Se requiere tener [docker](https://www.docker.com/get-started/) instalado en la máquina host. 

### Para descargar a imagen y ejecutar
`docker run -d -e url=http://localhost:3002 -p 3002:2368 --name ghost_4.44.0 ghost:4.44.0`

### Desde carpeta de proyecto instalar Cypress
`npm install cypress --save-dev`

### Ejecutar
`cypress open`

si no abre cypress con el comando anterior pruebe ir directo a la carpeta en **node_modules**

`./node_modules/.bin/cypress open`