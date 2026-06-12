Sistema de Gestión de Biblioteca

 Descripción General

El Sistema de Gestión de Biblioteca es una aplicación desarrollada en Java que permite administrar el préstamo de libros dentro de una biblioteca. El sistema cuenta con una interfaz gráfica que facilita la gestión de libros, usuarios y préstamos.

 Objetivo

Automatizar el control de préstamos y devoluciones de libros, permitiendo un registro organizado de usuarios y material bibliográfico.

 Tecnologías Utilizadas

* Java
* Java Swing (Interfaz gráfica)
* SQLite (Base de datos)
* JDBC (Conexión a base de datos)
* NetBeans IDE

 Funcionalidades Principales

 Gestión de Libros

* Consulta de libros registrados.
* Búsqueda de libros por título o autor.
* Visualización de disponibilidad.

 Gestión de Usuarios

* Registro de usuarios.
* Consulta de usuarios registrados.

 Gestión de Préstamos

* Registro de préstamos de libros.
* Control de devoluciones.
* Actualización automática del estado de disponibilidad de los libros.

 Estructura de la Base de Datos

El sistema utiliza tres tablas principales:

* Libros
* Usuarios
* Préstamos

Las relaciones permiten asociar cada préstamo con un usuario y un libro específico.

 Características Técnicas

* Uso de transacciones para garantizar la integridad de los préstamos.
* Persistencia de datos mediante SQLite.
* Interfaz gráfica amigable desarrollada con Swing.
* Validación básica de datos para evitar registros duplicados.


bade de datos:


CREATE TABLE libros (
id INTEGER PRIMARY KEY AUTOINCREMENT,
titulo TEXT NOT NULL,
autor TEXT NOT NULL,
genero TEXT,
disponible INTEGER DEFAULT 1
);

CREATE TABLE usuarios (
id INTEGER PRIMARY KEY AUTOINCREMENT,
nombre TEXT NOT NULL,
email TEXT UNIQUE NOT NULL,
telefono TEXT
);

CREATE TABLE prestamos (
id INTEGER PRIMARY KEY AUTOINCREMENT,
libro_id INTEGER NOT NULL,
usuario_id INTEGER NOT NULL,
fecha_prestamo TEXT NOT NULL,
fecha_devolucion TEXT,
estado TEXT DEFAULT 'activo',
FOREIGN KEY (libro_id) REFERENCES libros(id),
FOREIGN KEY (usuario_id) REFERENCES usuarios(id)
);
