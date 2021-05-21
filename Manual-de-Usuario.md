### 1. Menu Principal
El menu aparecera de la siguiente manera:

¡Hola! Bienvenido a ProcesadoresDB
¿Que tipo de usuario eres?
    1. Admin
    2. Usuario estandar
    3. Salir

Escribe una de las opciones

En este menu debemos seleccionar que tipo de usuario somos:

  - Admin: Tenemos permiso de escritura sobre la base de datos, lo que se traduce en que podremos insertar, modificar y eliminar elementos, además de las acciones que pdoria hacer un usuario (buscar y listar).

  - Usuario estandar: Este usuario solo tiene permisos de lectura, lo que le permite buscar en las tablas y listarlas.

### 2. Menu Admin

Nos aparecera el siguiente menu:

Usted ha iniciado sesion como Admin
¿Que accion desea realizar?
1. Insertar
2. Modificar
3. Eliminar
4. Buscar
5. Listar
6. Salir

Escribe una de las opciones

Cada una de las acciones hace lo siguiente

  - Insertar: Nos permite insertar un campo en la tabla que deseemos, colocandole todos sus atributos. La tabla Procesadores tiene una peculiaridad, y es que tambien nos hara una insercion en la tabla NombreProcesador y en la tabla ProcesadorGraficaIntegrada.

  - Modificar: Nos permite modificar un campo en la tabla que deseemos, pasandole todos sus atributos.

  - Eliminar: Nos permite eliminar un campo en la tabla que deseemos, pasandole solamente la id del campo que deseemos eliminar.

  - Buscar: Nos permite encontrar un campo en alguna tabla mediante su id.

  - Listar: Nos listara todos los campos existentes en la tabla que seleccionemos.

### 3. Menu Usuario

Nos aparecera el siguiente menu:

Usted ha iniciado sesion como Usuario
¿Que accion desea realizar?
1. Buscar
2. Listar
3. Salir

Escribe una de las opciones

Cada una de las acciones hace lo siguiente

  - Buscar: Nos permite encontrar un campo en alguna tabla mediante su id.

  - Listar: Nos listara todos los campos existentes en la tabla que seleccionemos.

### 4. Insertar

Nos aparecera el siguiente menu:

¿En que tabla deseas insertar una nueva fila?
1. Arquitectura
2. Fabricante
3. Grafica integrada
4. Procesador
5. Placa Base
6. Zocalo
7. Salir

Escribe una de las opciones

Cada una de las opciones hace lo siguiente:

  - Arquitectura: Nos permite crear un campo en la tabla Arquitectura, escribiendo para ello los siguientes atributos:
    - Id: Esta sera la id por la que se identificara a la arquitectura en la tabla, es decir, su Primary Key.
    - Version: Por ahora, solo existen dos versiones de arquitecturas para procesadores, estas son ARM o x86-64.
    - Diseño: Este es el propio nombre de la arquitectura, por ejemplo "Comet Lake", "Zen 2" o "Cortex-A78".
    - Estandar: Este atributo es opcional, ya que los procesadores ARM no lo tienen. Existen dos estandares relevantes en el mercado a dia de hoy, el de Intel (Intel 64) y el de AMD (AMD 64), lo que no significa que en el futuro esto pueda variar.
    - Tecnologia: Este atributo es opcional, ya que los procesadores x86-64 no lo tienen. Existen dos tecnologias actuales en ARM, estas son Thumb y Jazzelle, ganando bastante relevancia la primera estos ultimos años.

<a href="https://drive.google.com/uc?export=view&id=<1J4wU1VJgDi9R97VdTBHjhAryQ8WUI8-B>"><img src="https://drive.google.com/uc?export=view&id=1J4wU1VJgDi9R97VdTBHjhAryQ8WUI8-B" style="width: 650px; max-width: 100%; height: auto" title="Click to enlarge picture" />