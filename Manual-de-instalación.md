### Indice (Aun no esta)

1. INTRODUCCION

    1.1 Objeto
        
    Este manual describe como instalar ProcesadoresDB, una base de datos que es capaz de almacenar una gran cantidad de procesadores e 
    información relacionada con ellos.

    El manual asume que tiene conocimientos basicos sobre su sistema operativo y que sabe desenvolverse en operaciones basicas como 
    gestion de archivos y carpetas.

    Para obtener ayuda adicional o si alguna de sus dudas no ha sido resuelta puede probar a ponerse en contacto con [Alejandro1901](https://github.com/Alejandro1901) o con [GersanCabo](https://github.com/GersanCabo)

    1.2 Alcance

    Este manual se dirige a cualquier usuario que quiera utilizar la base de datos y no sepa como instalarla en su dispositivo

2. DESCRIPCION DEL SISTEMA

    2.1 Antecedentes

    Esta base de datos se ideo con el objetivo de almacenar una gran cantidad de procesadores de diferentes fabricantes, tenemos como objetivo darle a la gente una herramienta donde puedan identificar diferentes tipos de procesadores y donde estará almacenada una cantidad inmensa de información sobre diferentes procesadores.

    La ventaja principal de nuestra herramienta respecto a las ya existentes en las paginas oficiales de los fabricantes, es que, en nuestra base de datos, estarán almacenados procesadores de distintas marcas, con lo que nuestros usuarios podrán encontrar productos indistintamente de quien sea su fabricante.

    2.2 Herramientas fundamentales

    Sera necesario contar en nuestro ordenador con el **JRE** de JAVA (tambien valdra el **JDK** o **OpenJDK**)
    > La funcion del JRE es permitir la ejecucion de programas Java, motivo por el que lo necesitamos, ya que nuestra base de datos es gestionada a traves de un programa Java.

3. RECURSOS HARDWARE

    3.1 Requisitos de hardware

    El consumo de recursos de nuestro programa es minimo, con lo que no creemos que esto vaya a ser un problema a la hora de instalarlo.

    No obstante, el JRE tiene unos requisitos minimos:

    * RAM: 128 MB
    * Espacio en disco: 124 MB para JRE; 2 MB para Java Update
    * Procesador: Mínimo Pentium 2 a 266 MHz

4. RECURSOS SOFTWARE

    4.1 Sistema Operativo

    Podemos asegurar la instalacion del JRE en los siguientes SO:

    Windows

    Windows 10 (8u51 y superiores)
    Windows 8.x (escritorio)
    Windows 7 SP1
    Windows Vista SP2
    Windows Server 2008 R2 SP1 (64 bits)
    Windows Server 2012 y 2012 R2 (64 bits)

    Mac OS

    Mac con Intel que ejecuta Mac OS X 10.8.3+, 10.9+
    Privilegios de administrador para la instalación

    Linux

    Oracle Linux 5.5+1
    Oracle Linux 6.x (32 bits), 6.x (64 bits)2
    Oracle Linux 7.x (64 bits)2 (8u20 y superiores)
    Red Hat Enterprise Linux 5.5+1 6.x (32 bits), 6.x (64 bits)2
    Red Hat Enterprise Linux 7.x (64 bits)2 (8u20 y superiores)
    Suse Linux Enterprise Server 10 SP2+, 11.x
    Suse Linux Enterprise Server 12.x (64 bits)2 (8u31 y superiores)
    Ubuntu Linux 12.04 LTS, 13.x
    Ubuntu Linux 14.x (8u25 y superiores)
    Ubuntu Linux 15.04 (8u45 y superiores)
    Ubuntu Linux 15.10 (8u65 y superiores)

5. INSTALACION Y CONFIGURACION DEL JRE

    Para instalar el JRE nos dirigimos directamente a la pagina de descarga (https://www.java.com/es/download/)

    Descargamos el instalador para nuestro SO y lo ejecutamos.

    Se iniciará el proceso de instalación. Haga clic en el botón Instalar para aceptar los términos de la licencia y continuar con la instalación. 

    ![java-welcome](https://github.com/Alejandro1901/ProcesadoresDB/blob/main/images/java_welcome-es.jpg)

    Oracle colabora con empresas que ofrecen distintos productos. Es posible que el instalador le ofrezca la opción de instalar estos programas como parte de la instalación de Java. Si no desea ninguno, haga clic en el botón Siguiente para proseguir con el proceso de instalación. 

    Se abrirán varios cuadros de diálogo con información para completar las últimas etapas del proceso de instalación; haga clic en Cerrar en el último cuadro de diálogo. Con esta acción se completará el proceso de instalación de Java. 