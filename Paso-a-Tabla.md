**FABRICANTE (1:1) - PROCESADOR (1:N)** -> Se propaga la clave de Fabricante a Procesador como clave foranea (cif_fabricante)

**GRAFICA_INTEGRADA (0:1) - PROCESADOR (0:N)** -> Creamos uan nueva tabla: PROCESADOR-GRAFICA_INTEGRADA (nombre_procesador(PK),id_grafica_integrada(FK)) que contendra como clave primaria la clave primaria del lado N (PROCESADOR) y como clave foranea la clave del lado 1 (GRAFICA_INTEGRADA).

**SOCKET (1:1) - PROCESADOR (1:N)** -> Se propaga la clave de Socket a Procesador como clave foranea (id_socket)

**SOCKET (1:1) - PLACA_BASE (1:N)** -> Se propaga la clave de Socket a Procesador como clave foranea (id_socket)

**ARQUITECTURA (1:1) - PROCESADOR (1:N)** -> Se propaga la clave de Arquitectura a Procesador como clave foranea (id_arquitectura)

* Resolución:

No hemos tenido que hacer cambios en la mayoría de tablas, excepto en la tabla PROCESADOR, en la cual desaparece el atributo id_socket y, en sustitución, creamos una nueva tabla que tendra la siguiente forma:

**PROCESADOR-GRAFICA_INTEGRADA** (id_procesador(PK),id_grafica_integrada(FK))
 - id_procesador: Es la clave primaria de la tabla PROCESADOR
 - id_grafica_integrada: Es la clave primaria de la tabla GRAFICA_INTEGRADA