**PROCESADOR** (id(PK), CodigoFabricante(FK),id_grafica(FK), id_socket(FK), id_arquitectura(FK), nombre, modelo, generacion, fecha_lanzamiento, litografia, nucleos, hilos, frec_basica, frec_turbo, tdp, precio-medio)

**GRAFICA_INTEGRADA** (id(PK), nom_grafica, frec_basica, frec_max, resolucion)

**SOCKET** (id(PK), tipo, tecnologia, fecha_lanzamiento)

**PLACA_BASE** (id(PK), nombre,  id_socket(FK))

**FABRICANTE** (CodigoFabricante(PK), nombre, direccion, pais, ciudad, codigo_postal, telefono, correo, web)
 - Telefono: Solo 1 telefono
 - Correo: Solo 1 correo
 - Web: Solo 1 web

**ARQUITECTURA** (id(PK), version, diseño)
 relacion isa arquitectura -> Exclusiva y total

    * **ARM** (tecnologia)

        * Tecnologia: Conjuntos de instrucciones adicionales e implementacion de ciertas arquitecturas (Thumb o Jazelle)
 
    * **x86-64** (estandar)
 
        * Estandar: Que estandar sigue dentro de la arquitectura x86-64 (Intel64 o AMD64)
 
 En esta entidad tenemos una relacion ISA debido a que las entidades ARM y x86-64, aunque cuentan con atributos comunes, tambien cuentan con campos que no comparten, por lo que la mejor manera de abordar este problema es aplicando los conceptos de generalización (mediante una superclase llamada ARQUITECTURA, la cual contara con los atributos comunes), especialización (mediante las dos subclases ARM y x86-64, las cuales tienen campos que las diferencian) y herencia (ya que los atributos de la superclase son compartidos por ambas subclases).
