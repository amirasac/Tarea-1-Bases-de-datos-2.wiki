# Creación paso a paso de la REST API en Ubuntu

[Prueba de funcionalidad del REST API](https://youtu.be/ESY9qBjISYY)

## Instalación de nodejs en Ubuntu

Abrimos la terminal e ingresamos lo siguiente: 

-`sudo apt install nodejs`, con esto se instalará nodejs.

Ahora para verificar que se descargo correctamente ingresamos lo siguiente:

-`sudo node -v`, esto nos mostrará la version nodejs que tenemos instalada.

Después instalamos el gestor de paquetes con el siguiente comando:

-`sudo apt install npm`, y con esto estará instalado el gestor de paquetes de nodejs.

## Creación de la RestAPI

En mi caso, descarge visual studio code como editor de texto.

Creé primero la carpeta restapi-node-postgre, esta carpeta se abrió desde visual, en visual vamos a la pestaña que dice file, luego selecionamos la opción open folder, aqui se abrira la carpeta desde visual, seguidamente de eso presionamos ctrl+shift+p para poder abrir una nueva terminal integrada, con esto se abre la terminal en la carpeta que abrimos anteriormente.

Una vez abierta la terminal ejecutamos el siguiente comando:

`npm init -y`, esto crea un archivo package.jason que describirá el proyecto.

Dentro de la carpeta que creamos anteriormente (restapi-node-postgre) creamos las siguientes carpetas y archivos:

-carpeta src, dentro de está carpeta creamos un archivo llamado index.js, que nos ayudará para arracar en servidor. También creamos dos carpetas más llamadas, routes y controllers.

Ahora instalaremos dos modulos, express y pg.

express: permite crear el servidor, definir las rutas que utilizaremos, recibir y procesar los datos de manera sencilla.

pg: me permitirá conectarme a postgres y realizar las consultas a las bases de datos.

ejecutamos lo siguiente en la terminal:

`sudo npm install express pg.`

Ahora nos dirigimos al archivo creado anteriormente index.js.

En una variable guardamos el requerimiento del modulo express, lo ejecutamos y lo guardamos en ptra variable llamada app, luego lo comenzaremos a escuchar en el puerto 4000 y mostraremos un mensaje por consola:

`const express = require('express');
 const app = express();
 app.listen(4000);
 console.log('Servidor en el puerto 4000');
`

En la carpeta routes creamos un archivo index.js (no importa que se llame igual ya que están en carpetas diferentes), aqui definiremos la rutas, importaremos la función llamada router, luego guardamos la ejecución en nuna variable:

`const {Router} = require('express');
 const router = Router();
 module.exports = router; 
`

Después se añadirá al archivo index.js de la carpeta src las rutas:

`const express = require('express');`

`const app = express();`

`app.use(require('./routes/index'));`

`app.listen(4000);`

`console.log('Servidor en el puerto 4000');`

Definiremos unos middlewares: 

`const express = require('express');`

`const app = express();`

`app.use(express.json());`

`app.use(express.urlencoded({extended: false}));`

`app.use(require('./routes/index'));`

`app.listen(4000);`

`console.log('Servidor en el puerto 4000');`

Instalaremos un modulo que nos permite reiniciar el servidor:

`sudo npm install nodemon -D`

Después abrimos el package.json y crearemos un nuevo scripts:

`"dev": "nodemon src/index.js"`,  Esto ejecutará el nodemon desde la carpeta src.

Ahora en la consola ejecutamos el comando dev:

`sudo npm run dev`, esto ejecutará los archivos apenas de guarden de forma automática.

En la carpeta controllers crearemos un archivo llamado index.controllers.js, aquí se almacenarán todas las funciones para conectarnos a la base de datos y aqui exportaremos las funciones. En idex de la carpeta routers importaremos el controller.

`const { } = require('../controllers/index.controllers')`

`module.exports = router;`

Ahora en controller estableceremos la conexión con postgres:

`const {Pool} = require('pg');`

Ahora en la terminal entraremos a postgres:

`sudo -u postgres psql`

Luego ingresamos la contraseña, luego creamos una carpeta llamada database y dentro de ella un script llamado Tarea1BSII.sql.

Dentro de este script tendremos la base de datos creada, asi como las tablas. 

Para crear la base de datos en la consola ingresamos:

`create database tarea1;`

Para ingresar a ella escribimos:

`\c tarea1`

Una vez adentro creamos la primera tabla llamada autores y después la tabla libros:

`create table autores(
    idAutor int primary key not null,
    nombre varchar(10) not null,
    apellido varchar(20) not null,
    direccion varchar(75) not null,
    telefono varchar(10) not null,
    correo text
);`

`create table libros(
    idlibro serial primary key not null,
    titulo varchar(20) not null,
    idAutor int,
    constraint fk_autor foreign key(idAutor) references autores(idAutor),
    ISBN varchar(15) not null,
    paginas int not null,
    edicion varchar(20) not null
);`

Luego insertamos datos en ambas tablas como en el siguiente ejemplo:

`insert into autores (idAutor, nombre, apellido, direccion, telefono, correo) values
(1, 'JK', 'Rowling', '19 st 9 ave', '86995623', 'jkrowling@gmail.com'),
(2, 'Paulo', 'Coelho', '26 st 10 ave', '77895246', 'paulocoelho@gmail.com');`

`insert into libros (titulo, idAutor, ISBN, paginas, edicion) values 
('Divergente', 10, '0062024027', 487, 'Primera edicion'),
('Cien años de soledad', 3, '844730619\l4', 471, 'Primera edicion'),
('Crepusculo', 9, '9789562398510', 502, 'Primera edicion');`

Crearemos un nuevo pool en index controllers y le daremos los paremostros de conexión:

`const pool = new Pool ({
    host: 'localhost',
    user: 'postgres',
    password: 'root',
    database: 'tarea1',
    port: '5432'
});`

Ahora comenzamos con las funciones:

### Get
Obtenemos todo los autores en la tabla.

`const getAutor = async (req, res) => 
{const respuesta = await pool.query('SELECT * FROM autores');
console.log(respuesta.rows);
res.status(200).json(respuesta.rows);
}`

`await` : es para hacerlo asincronico, mientras node esta ejecutando otras cosas.

`async` : es la función que contiene a await.

res.status(200).json(respuesta.rows) esto lo que hace es enviarnos los datos al navegador.

### Get by Id

En está función lo que hacemos es obtener un autor por medio de su id.

`const getAutorbyId = async (req, res) => {
    const id = req.params.id;
    const respuesta = await pool.query('select * from autores where idautor = $1', [id]);
    res.json(respuesta.rows);
}`

### Create autor

Creamos un nuevo autor.

`const createAutor = async (req, res) => {
    const {idautor, nombre, apellido, direccion, telefono, correo} = req.body;

    const respuesta = await pool.query('insert into autores (idautor, nombre, apellido, direccion, telefono, correo) values ($1, $2, $3, $4, $5, $6)', [idautor, nombre, apellido, direccion, telefono, correo]);
    console.log(respuesta);
    res.json({
        message: 'Autor agregado exitosamente',
        body: {
            user: {idautor, nombre, apellido, direccion, telefono, correo}
        }
    })
};`

### Update autor

Actualiza un autor por medio de su Id.

`const updateAutor = async (req, res) => {
    const id = req.params.id;
    const {nombre, apellido, direccion, telefono, correo} = req.body;
    const respuesta = await pool.query('update autores set nombre = $1, apellido = $2, direccion = $3, telefono = $4, correo = $5 where idautor = $6', [
        nombre,
        apellido,
        direccion,
        telefono,
        correo,
        id
    ]);
    console.log(respuesta);
    res.json('Autor actualizado exitosamente');
};`

### eliminar autor

Eliminamos un autor por medio de su Id.

`const eliminarAutor = async (req, res) =>{
    const id = req.params.id;
    const respuesta = await pool.query('delete from autores where idautor = $1', [id]);
    console.log(respuesta);
    res.json(`Autor ${id} eliminado exitosamente`);
};`

Hacemos exactamente lo mismo con la tabla libros.

Ahora exportamos todas esas funciones creadas.

`module.exports = {
    getAutor,
    getAutorbyId,
    createAutor,
    updateAutor,
    eliminarAutor,
    getLibro,
    getLibrobyId,
    createLibro,
    updateLibro,
    eliminarLibro
}`

Y guardamos el archivo.

Después en index routes agregamos la ruta de cada una de las funciones e importamos las funciones:

`const { getAutor, createAutor, getAutorbyId, eliminarAutor, updateAutor, getLibro, getLibrobyId, createLibro, updateLibro, eliminarLibro} = require('../controllers/index.controllers')`

Autores

`router.get('/autores', getAutor);`

`router.get('/autores/:id', getAutorbyId);`

`router.post('/autores', createAutor);`

`router.put('/autores/:id', updateAutor);`

`router.delete('/autores/:id', eliminarAutor);`

Libros

`router.get('/libros', getLibro);`

`router.get('/libros/:id', getLibrobyId);`

`router.post('/libros', createLibro);`

`router.put('/libros/:id', updateLibro);`

`router.delete('/libros/:id', eliminarLibro);`

Para probarlo yo utilicé una aplicación llamada insomnia, nos dirigimos al navegador y buscamos insomnia rest, entramos en la primera opcion y nos indica que si la queremos descargar para ubuntu le decimos que si y se comienza a descargar, posterior a eso nos redirige a una ventana donde nos indica como instalar la app.

Vamos a terminar e ingresamos los siguientes comandos;

`echo "deb [trusted=yes arch=amd64] https://download.konghq.com/insomnia-ubuntu/ default all" \
    | sudo tee -a /etc/apt/sources.list.d/insomnia.list`

`sudo apt-get update`

`sudo apt-get install insomnia`

Y listo con eso tendremos instalado la app insomnia para probar nuestra Rest api.











