* **id(PK):** int (Ej: 123451)

* **codigo_fabricante(FK):** Cadena de texto (Ej: S0794867B) (Referenciada a fabricante.CodigoFabricante)

* **id_grafica:** Int (Ej: 2) (Referenciada a grafica_integrada.id)

* **id_socket:** Int (Ej: 3) (Referenciada a socket.id)

* **id_arquitectura:** Int (Ej: 1) (Referenciada a arquitectura.id)

* **familia:** Cadena de texto (Ej: Core i7)

* **modelo:** Cadena de texto (Ej: I7700k)

* **generacion:** Int (Ej: 10)

* **fecha_lanzamiento:** Tipo Date (Ej: 21-02-2011)

* **nucleos:** Int (Ej: 4)

* **hilos:** Int (Ej: 8)

* **frecuencia:** Float (Ej: 3,80)

* **overclock:** boolean (Ej: 5,10)

* **tdp:** Int (Ej: 125) (Thermal Design Power, que es lo que mide cuanto se llega a calentar el procesador o cuando va dejando de rendir al maximo)

* **precio_medio** Float (Ej: 215€) 