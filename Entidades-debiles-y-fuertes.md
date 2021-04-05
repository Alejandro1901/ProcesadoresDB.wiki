ENTIDADES DEBILES-FUERTES

- PROCESADOR: Es una entidad fuerte, ya que tiene existencia por si misma, al no depender de ninguna de las otras entidades para que tenga sentido su existencia en la base de datos.

- FABRICANTE: Es una entidad fuerte, ya que tiene existencia por si misma, al no depender de la existencia de procesador para seguir teniendo sentido su existencia.

- GRAFICA_INTEGRADA: Es una entidad debil, ya que, sin el procesador, guardar las graficas integradas dejaria de tener sentido por la propia logica de la base de datos.

- SOCKET: Es una entidad debil, ya que, sin la placa base y sin el procesador, deajria de tener snetido guardar los distintos sockets, ya que perderian su utilidad dentro de la propia base de datos.

- PLACA_BASE: Es una entidad fuerte, ya que, independientemente de que socket exista o no, las placas base no pierden el sentido de su existencia al no depender de ninguna otra tabla.

- ARQUITECTURA: Es una entidad fuerte, ya que, la arquitectura, al ser un modelo sobre como se debe diseñar y estructurar una cpu, no tiene dependencia de ningun tipo con la existencia de los propios procesadores. Esto debido a que un modelo es una entidad abstracta (una idea) que no necesita de la existencia de una entidad concreta (un objeto fisico) para tener sentido.