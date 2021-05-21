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

  - Fabricante: Nos permite crear un campo en la tabla Fabricante, escribiendo para ello los siguientes atributos:
    - Codigo: El codigo por el que se identifica al fabricante, en España se usa el NIF pero variara en otros paises.
    - Codigo Postal: El codigo postal del lugar donde se ubica la sede del fabricante.
    - Nombre: Nombre empresarial.
    - Numero: Numero de la direccion de la sede del fabricante.
    - Pais: Pais donde se ubica la sede del fabricante.
    - Calle: Calle donde se ubica la sede del fabricante.
    - Telefono: Telefono de contacto para comunicarse con el fabricante.
    - Correo: Correo de contacto para comunciarse con el fabricante.
    - Web: Web oficial del fabricante.

  - GraficaIntegrada: Nos permite crear un campo en la tabla GraficaIntegrada, escribiendo para ello los siguientes atributos:
    - Id: Es la ID con la que se identificara la grafica integrada en la BBDD.
    - Nombre de la grafica integrada: Es el nombre comercial de la grafica integrada.
    - Frecuencia basica: Este numero identifica la velocidad, en una situacion normal, de la grafica integrada.
    - Frecuencia turbo: Este numero identifica la velocidad, en una situacion demandante, de la grafica integrada.
    - Memoria maxima: Es la cantidad de memoria RAM que sera capaz de utilizar la grafica integrada.
    - Resolucion: La maxima resolucion soportada por el procesador (720p, 1080p, 2K, 4K, 8K o,incluso, 16K).

  - Procesador: Nos permite crear un campo en la tabla Procesador, en la tabla NombreProcesador y relacionar nuestro procesador con una grafica integarda si la tuviese, modificando para ello un campo en la tabla ProcesadorGraficaIntegrada. Para ello escribimos los siguientes atributos:
    - Id: Es la id con la que sera identificado el procesador en la propia BBDD.
    - Codigo del fabricante: Es el codigo del farbricante de ese procesador.
    - Id del socket: Es la id del socket compatible con ese procesador.
    - Id de la arquitectura: Es la id de la arquitectura que posee ese procesador.
    - Modelo del procesador: Es el nombre del modelo por el que se conoce a ese procesador.
    - Fecha de lanzamiento: Es la fecha de lanzamiento de ese procesador.
    - Numero de nucleos: El numero de nucleos de ese procesador.
    - Numero de hilos: El numero de hilos de ese procesador.
    - Frecuencia: Este numero muestra las operaciones por segundo que es capaz de realizar cada nucleo del procesador.
    - Overclock: ¿Se puede hacer overclock al procesador? En caso afirmativo sera true, en caso negativo sera false.
    - TDP: Es la maxima potencia que es capaz de usar el dispositivo, afectara a su consumo y al calor que genera.
    - Precio: Es el precio recomendado del procesador.
    - Familia: Es la familia a la que pertenece el procesador.
    - Generacion: Es la generacion del procesador, en caso de que no se divida por generaciones tendra la generacion 1.
    - Id de la grafica integrada: En caso de que el procesador tengaa grafica integrada, aqui se mostrara la misma.

  - Placa base: Nos permite crear un campo en la tabla PlacaBase, para ello escribimos los siguientes atributos:
    - Id: Es la ID con la que se identificara la placa base en la BBDD.
    - Id del socket: Es la id del socket que equipa la placa base.
    - Nombre de la placa base: Es el nombre comercia de la placa base.

  - Zocket: Nos permite crear un campo en la tabla Zocalo, para ello escribimos los siguientes atributos:
    - Id: Es la ID con la que se identificara el zocalo en la BBDD.
    - Tipo: Es el nombre del propio zocalo.
    - Tecnologia: Es la tecnologia utilizada para la conexion del CPU con el Socket (LGA,PGA,BGA).
    - Fecha del lanzamiento: Es la fecha en la que se lanzo el socket.

### 4. Modificar

Nos aparecera el siguiente menu:

¿En que tabla desea modificar una fila?
1. Arquitectura
2. Fabricante
3. Grafica integrada
4. Procesador
5. NombreProcesador
6. ProcesadorGraficaIntegrada
7. Placa Base
8. Zocalo
9. Atras
Escribe una de las opciones

Escribe una de las opciones

Cada una de las opciones hace lo siguiente:

  - Arquitectura: Nos permite crear un campo en la tabla Arquitectura, escribiendo para ello los siguientes atributos:
    - Id: Esta sera la id por la que se identificara a la arquitectura en la tabla, es decir, su Primary Key.
    - Version: Por ahora, solo existen dos versiones de arquitecturas para procesadores, estas son ARM o x86-64.
    - Diseño: Este es el propio nombre de la arquitectura, por ejemplo "Comet Lake", "Zen 2" o "Cortex-A78".
    - Estandar: Este atributo es opcional, ya que los procesadores ARM no lo tienen. Existen dos estandares relevantes en el mercado a dia de hoy, el de Intel (Intel 64) y el de AMD (AMD 64), lo que no significa que en el futuro esto pueda variar.
    - Tecnologia: Este atributo es opcional, ya que los procesadores x86-64 no lo tienen. Existen dos tecnologias actuales en ARM, estas son Thumb y Jazzelle, ganando bastante relevancia la primera estos ultimos años.

  - Fabricante: Nos permite crear un campo en la tabla Fabricante, escribiendo para ello los siguientes atributos:
    - Codigo: El codigo por el que se identifica al fabricante, en España se usa el NIF pero variara en otros paises.
    - Codigo Postal: El codigo postal del lugar donde se ubica la sede del fabricante.
    - Nombre: Nombre empresarial.
    - Numero: Numero de la direccion de la sede del fabricante.
    - Pais: Pais donde se ubica la sede del fabricante.
    - Calle: Calle donde se ubica la sede del fabricante.
    - Telefono: Telefono de contacto para comunicarse con el fabricante.
    - Correo: Correo de contacto para comunciarse con el fabricante.
    - Web: Web oficial del fabricante.

  - GraficaIntegrada: Nos permite crear un campo en la tabla GraficaIntegrada, escribiendo para ello los siguientes atributos:
    - Id: Es la ID con la que se identificara la grafica integrada en la BBDD.
    - Nombre de la grafica integrada: Es el nombre comercial de la grafica integrada.
    - Frecuencia basica: Este numero identifica la velocidad, en una situacion normal, de la grafica integrada.
    - Frecuencia turbo: Este numero identifica la velocidad, en una situacion demandante, de la grafica integrada.
    - Memoria maxima: Es la cantidad de memoria RAM que sera capaz de utilizar la grafica integrada.
    - Resolucion: La maxima resolucion soportada por el procesador (720p, 1080p, 2K, 4K, 8K o,incluso, 16K).

  - Procesador: Nos permite crear un campo en la tabla Procesador, en la tabla NombreProcesador y relacionar nuestro procesador con una grafica integarda si la tuviese, modificando para ello un campo en la tabla ProcesadorGraficaIntegrada. Para ello escribimos los siguientes atributos:
    - Id: Es la id con la que sera identificado el procesador en la propia BBDD.
    - Codigo del fabricante: Es el codigo del farbricante de ese procesador.
    - Id del socket: Es la id del socket compatible con ese procesador.
    - Id de la arquitectura: Es la id de la arquitectura que posee ese procesador.
    - Modelo del procesador: Es el nombre del modelo por el que se conoce a ese procesador.
    - Fecha de lanzamiento: Es la fecha de lanzamiento de ese procesador.
    - Numero de nucleos: El numero de nucleos de ese procesador.
    - Numero de hilos: El numero de hilos de ese procesador.
    - Frecuencia: Este numero muestra las operaciones por segundo que es capaz de realizar cada nucleo del procesador.
    - Overclock: ¿Se puede hacer overclock al procesador? En caso afirmativo sera true, en caso negativo sera false.
    - TDP: Es la maxima potencia que es capaz de usar el dispositivo, afectara a su consumo y al calor que genera.
    - Precio: Es el precio recomendado del procesador.

  - Placa base: Nos permite crear un campo en la tabla PlacaBase, para ello escribimos los siguientes atributos:
    - Id: Es la ID con la que se identificara la placa base en la BBDD.
    - Id del socket: Es la id del socket que equipa la placa base.
    - Nombre de la placa base: Es el nombre comercia de la placa base.

  - Zocket: Nos permite crear un campo en la tabla Zocalo, para ello escribimos los siguientes atributos:
    - Id: Es la ID con la que se identificara el zocalo en la BBDD.
    - Tipo: Es el nombre del propio zocalo.
    - Tecnologia: Es la tecnologia utilizada para la conexion del CPU con el Socket (LGA,PGA,BGA).
    - Fecha del lanzamiento: Es la fecha en la que se lanzo el socket.

<a href="https://drive.google.com/uc?export=view&id=<1J4wU1VJgDi9R97VdTBHjhAryQ8WUI8-B>"><img src="https://drive.google.com/uc?export=view&id=1J4wU1VJgDi9R97VdTBHjhAryQ8WUI8-B" style="width: 650px; max-width: 100%; height: auto" title="Click to enlarge picture" />