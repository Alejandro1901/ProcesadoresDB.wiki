Tras normalizar han surgido los siguientes cambios:

- PROCESADOR1(id(PK), codigo_fabricante(FK),id_socket(FK), id_arquitectura(FK), modelo(FK), fecha_lanzamiento, nucleos, hilos, frecuencia, overclock(boolean),tdp, precio_medio)

- NOMBRE_PROCESADOR (modelo_procesador(PK),familia, generacion)

- FABRICANTE (codigo(PK), codigo_postal(FK), nombre, numero, ciudad, pais, telefono, correo, web)

- FABRICANTE_CIUDAD (codigo_postal_fabricante(PK), ciudad)

![](https://github.com/Alejandro1901/ProcesadoresDB/blob/main/images/normalizacio.png)