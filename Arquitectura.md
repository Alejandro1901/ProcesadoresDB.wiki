* **id(PK):** Int (Ej: 1)

* **version:** Cadena (Ej: ARM) (podria ser un enum de ARM y x86-64)

* **diseño:** Cadena (Ej: ARMv7-A)

## ARM
* **tecnologia:** Cadena (Ej: Thumb) (podria ser un enum de Thumb y Jazelle)

## x86-64
* **estandar:** Cadena (Ej: Intel 64) (podria ser un enum de AMD 64 y de Intel 64)


En esta entidad tenemos una relacion ISA debido a que las entidades ARM y x86-64, aunque cuentan con atributos comunes, tambien cuentan con campos que no comparten, por lo que la mejor manera de abordar este problema es aplicando los conceptos de generalización (mediante una superclase llamada ARQUITECTURA, la cual contara con los atributos comunes), especialización (mediante las dos subclases ARM y x86-64, las cuales tienen campos que las diferencian) y herencia (ya que los atributos de la superclase son compartidos por ambas subclases).