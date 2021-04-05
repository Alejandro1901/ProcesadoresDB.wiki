**PROCESADOR** (nombre(PK), cif_fabricante(FK), modelo, generacion, fecha_lanzamiento, litografia, nucleos, hilos, frec_basica, frec_turbo, tdp, id_grafica(FK), id_socket(FK), id_arquitectura(FK))

**GRAFICA_INTEGRADA** (id(PK), nom_grafica, frec_basica, frec_max, memoria_max, 4k)

**SOCKET** (id(PK), tipo, tecnologia, fecha_lanzamiento)

**PLACA_BASE** (id(PK), nombre,  id_socket(FK))

**FABRICANTE** (cif(PK), nombre, direccion, telefono, correo, web)
 - Telefono: Solo 1 telefono
 - Correo: Solo 1 correo
 - Web: Solo 1 web

**ARQUITECTURA** (id(PK), version, diseño)
 relacion isa arquitectura -> Exclusiva y total
 	- **ARM** (tecnologia)
 - Tecnologia: Conjuntos de instrucciones adicionales e implementacion de ciertas arquitecturas (Thumb o Jazelle)
 
 	- **AMD64** (estandar)
 
 - Estandar: Que estandar sigue dentro de la arquitectura AMD64 (x86-64 o AMD64)
 
 En esta entidad tenemos una relacion ISA debido a que las entidades ARM y AMD64, aunque cuentan con atributos comunes, tambien cuentan con campos que no comparten, por lo que la mejor manera de abordar este problema es aplicando los conceptos de generalización (mediante una superclase llamada ARQUITECTURA, la cual contara con los atributos comunes), especialización (mediante las dos subclases ARM y AMD64, las cuales tienen campos que las diferencian) y herencia (ya que los atributos de la superclase son compartidos por ambas subclases).
 
**CARDINALIDADES**
 
- Fabricante crea 1 o más procesadores.
- Procesador puede ser creado por un unico fabricante

- Procesador puede tener una o ninguna grafica integrada
- Grafica integrada puede estar en 0 o en muchos procesadores instalada

- Procesador puede alojarse solamente en un tipo de socket especifico
- Un socket puede ser compatible con varios procesadore

- Placa base puede tener solamente un tipo de socket, incluso cuando tiene varios sockets la propia placa
- Un modelo de socket puede estar en varias placas base

- Procesador pertenece solamente a una arquitectura
- Una arquitectura puede ser la base de 1 a muchos procesadores