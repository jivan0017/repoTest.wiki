**DESCARGAR E INSTALAR MAVEN 3.3.3 EN WINDOWS 8**


* Saludo compañeros! pronto tendré un espacio más cómodo y _PRO_ para compartir mis aportes, por ahora les comentare como instalar y configurar adecuadamente MAVEN en sus PCS cuyo sistema operativo sea ese, si me refiero al problemático WINDOWS 8:

1 ). Se dirigen a la pagina oficial de maven: [página de descarga de maven](https://maven.apache.org/download.cgi) bajan un poco el Scroll y seleccional preferiblemente el archivo comprimido en formato ZIP.
![SELECCIONAR EL PAQUETE A DESCARGAR](http://s19.postimg.org/59mxnes5v/maven1.png)

***

2 ). Una vez descargado y descomprimido el archivo, solo basta copiar esa carpeta, y pegarla en un lugar de preferencia donde allí alojemos varias instancias o versiones de MAVEN posteriores, en mi caso lo tendré en la unidad D:
![SELECCION DE PARTICION](http://s19.postimg.org/4le34gtg3/maven2.png)

***

3 ). Luego según convenciones para la creación de variables de entorno para maven según fuentes de youtube se crean par variables de entorno DEL SISTEMA, es muy importante destacar esto ultimo ya que en la primera parte de la ventana esta la opción para crear variables de entorno a nivel de usuario, la primer variable que nos creamos será "M2_HOME" la cual tendría como valor la ruta donde colocamos la carpeta de maven descomprimida:


![variable de entorno del sistema #1](http://s19.postimg.org/3lsdmi3o3/variable_Entorno1.png)


***


 Después de haber creado "M2_HOME", se crean otra variable del sistema la cual apuntara a la anterior, y ésta si contendría en su path, la tipica carpeta: "BIN" , quedando de ésta manera:

![variable de entorno de sistema #2](http://s19.postimg.org/wcp7ck9hv/variable_Entorno2.png)

***

4 ). Una vez creadas, dan aceptar, aceptar, muy importante! que no den cancelar por error o por querer cerrar las ventanas de fondo. Hecho ésto ahora solo queda comprobar que efectivamente tenemos instalado y apuntando a la ruta previamente configurada, para lo cual solo basta con pulsar los comandos del teclado: [ **Ctrl + X ** y luego solo presionan una vez mas la tecla: ** a ** ]  => éste atajo rapido para windows nos abrira automaticamente la consola en modo administrador, y tan solo escriben:  ** mvn -version ** y deberia salir la version correspondiente, en éste caso la ultima, saludos :)

![COMPROBAR EN CONSOLA](http://s19.postimg.org/3x9tz9k43/maven_Console1.png)