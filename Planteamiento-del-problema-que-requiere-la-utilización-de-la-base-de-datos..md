El planteamiento de nuestra base de datos es almacenar la mayor cantidad de procesadores de diferentes fabricantes que hay en el mundo, tenemos como objetivo darle a la gente una herramienta donde puedan identificar diferentes tipos de procesadores y donde estará almacenada una cantidad inmensa de información sobre diferentes procesadores, pero nuestra idea principal es que puedas comparar la calidad de los diferentes tipos de procesadores y puedas elegir, a tu idea, el mejor procesador para ti y para el uso que le quieras dar.

La ventaja principal de nuestra herramienta respecto a las ya existentes en las paginas oficiales de los fabricantes, es que, en nuestra base de datos, estarán almacenados procesadores de distintas marcas, con lo que nuestros usuarios podrán realizar comparaciones entre productos indistintamente de quien sea su fabricante. Este servicio que ofrecemos facilitara la vida a muchos internautas y nos podría hacer conseguir un buen nicho de usuarios.
PROCESADOR (nombre(PK), marca, modelo, generacion, fecha_lanzamiento, litografia, nucleos, hilos, frec_basica, frec_turbo, tdp, id_grafica, id_socket, id_arquitectura)

PROCESADOR (nombre(PK), cif_fabricante(FK), modelo, generacion, fecha_lanzamiento, litografia, nucleos, hilos, frec_basica, frec_turbo, tdp, id_grafica(FK), id_socket(FK), id_arquitectura(FK))

GRAFICA_INTEGRADA(id(PK), nom_grafica, frec_basica, frec_max, memoria_max, 4k)

SOCKET(id(PK), tipo, tecnologia, fecha_lanzamiento)

FABRICANTE (cif(PK), nombre, direccion, telefono, correo, web)
 - Telefono: Solo 1 telefono
 - Correo: Solo 1 correo
 - Web: Solo 1 web

ARQUITECTURA(id(PK), version, diseño)
 relacion isa arquitectura -> Exclusiva y total
   - ARM (tecnologia)
     - Tecnologia: Conjuntos de instrucciones adicionales e implementacion de ciertas arquitecturas (Thumb o Jazelle)
 
   - AMD64 (estandar)
 
     - Estandar: Que estandar sigue dentro de la arquitectura AMD64 (x86-64 o AMD64)
 
 En esta entidad tenemos una relacion ISA debido a que las entidades ARM y AMD64, aunque cuentan con atributos comunes, tambien cuentan con campos que no comparten, por lo que la mejor manera de abordar este problema es aplicando los conceptos de generalización (mediante una superclase llamada ARQUITECTURA, la cual contara con los atributos comunes), especialización (mediante las dos subclases ARM y AMD64, las cuales tienen campos que las diferencian) y herencia (ya que los atributos de la superclase son compartidos por ambas subclases).
