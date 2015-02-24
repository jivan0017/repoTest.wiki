***

#MEMORIAS DE UN APRENDIZ DE GIT

>Lo que realmente me motivó a escribir este apartado teniendo en cuenta de que es un área para la documentación de proyectos en GITHUB, es precisamente enfocar un objetivo y una vez planificado en términos generales, ir aplicando una serie de comandos GIT que a decir verdad, a través del ensayo y el error supe realmente para que se utilizan. MEMORIAS DE UN APRENDIZ DE GIT recopila esa experiencia a través de ejemplos reales para ir adquiriendo conocimiento y experiencia en git (USO PRACTICO DE LOS COMANDOS).

***

```java
public Menu Principal
```
***
* ) COMANDOS BASICOS WINDOWS    [Comandos basicos de WINDOWS](comandos_Basicos)  :8ball: 
* )  AUTOMATIZAR COMANDOS BASICOS - GIT [Automatizacion Commands](Automatizacion Comandos   GIT)
* ) Branches - Ramas  [visualizacion de branches en consola](Branches-Ramas)
* ) CREACION / ACTUALIZACION DE USUARIOS DEL SISTEMA?    :1234: 

***
*_*  recuerdo que lo hice, como es que era?
***
```java
//aqui editamos o sobre escribimos el usuario existente
git config --global user.name "miOtroUserAeditar"

//de igual manera, se edita o sobre escribe el correo registrado:
git config --global user.email "nuevoCorreo@dominio"
```
***
un problema
    muy tipico, recordaba sacando mis apuntes tratando de encontrar ese dato... el problema era que lo había 
    escrito por ahi.. entre tantas hojas :(   , pero recorde, :) de parte de nuestro querido profesor que bien
    dijo en sus clases como actualizar este dato desde la consola,  POWER SHELL??? y si soy usuario WINDOWS?? 
    calma, al haber instalado muy juiciosos GIT para desktop ya me aparecerá el SHELL para ejecutar los comandos
    GIT.

***
![Consola GIT - for Windows](http://imagizer.imageshack.us/v2/1024x768q90/540/itZN7d.jpg)
***
* ) SSH (Security Shell): todo estaba en armonia hasta que me dio por conectarme via SSH a mi repositorio central
    de GITHUB, y paso algo lo cual hizo que entendiera aun mas la INMINENTE migracion de S.O (Sistema Operativo)         :P  ,  por ahora, hablando de Windows eight, hay que hacer una descarga extra, al menos descarga en terminos generales porque segun lo aprendido hasta el momento, se habla de clonar un repositorio remoto de la central GITHUB - asociada a nuestra cuenta, --por ahora se omite el paso de registro pero lo incluiré como una memoria extra-- . 

* ) tendremos entonces desde nuestra cuenta GITHUB, ubicados en nuestro navegador, buscamos esto: "msysgit" sencillamente una vez rastreado presionamos FORK para traerlo hasta nuestro repositorio central GITHUB y poder asi aplicar unos comandos para CLONARLO a nuestro PC - LOCAL - DEPLOYMENT - AREA
***
![obteniendo una copia del proyecto externo hasta nuestro repositorio](http://imagizer.imageshack.us/v2/1024x768q90/908/WRXGYE.jpg)
***
Luego, tras hacer un poco de MEMORIA, recorde que el profesor indico claramente que si queremos hacer uso del comando CLONE, tendremos primero que conectarnos a dicho repositorio, "COMANDO REMOTE", asi es, buscar nuevamente
en mis apuntes aquellos y revisar los comandos git remote add origin URL, git clone URL PERO, antes de ejecutar esos comandos, hay que inicializar como paso INICIAL la carpeta desde la que nos encontramos e indica claramente la consola de GIT - WINDOWS, INICIALIZAR:  git  +  ENTER  ,  para comodidad de lectura de los comandos decidí utilizar el famoso: "//" y el texto delante de ese doble caracter barra no tiene repercusión alguna en la ejecucion de comandos GIT, es solo para contextualizar el foco de lo que se está trabajando:
***
```java
// este comando inicializa un repositorio
git init

// vemos un estado de nuestro repositorio:
git status

//ver con que repositorio remoto tenemos vias de acceso:
git remote -v

//en caso de no tener conexines, entonces creamos una:
git remote add origin https://github.com/[TU_USUARIO]/msysgit

//comprobar nuevamente
git remote -v

// una vez nos conectamos en el paso anterior, ahora si podremos clonar:
git clone https://github.com/[TU_USUARIO]/msysgit

```

***

### comandos utilizados:  memoria REAL :  ###
![comandos en accion](http://imagizer.imageshack.us/v2/1024x768q90/537/dF4P38.jpg)
***


***
COMANDOS PARA DESPLAZARSE ENTRE DISTINTAS RAMAS, CREAR UNA RAMA -pre-prodBranch- para finalmente ir copiando
a estas ramas o BRANCHES el contenido de la rama maestra CENTRAL local - master -

```java
// basta con poner git checkout [nombre de la rama ] + command Enter
git checkout master
```
![comandos BRANCH](http://imagizer.imageshack.us/v2/1024x768q90/537/k14Zkn.jpg)

***

# Generando una llave SSH #
Ahora bien, para generar una llave publica y privada (SOLO NOSOTROS LA DEBEMOS DE TENER, Y EN CUYO CASO NO TIENE EXTENSION -PRIV- como si lo tiene la llave publica, ej: "MiLlavePublica.pub", bueno en fin, lo interesante aca era poder generar eso con un comando, como?:

```java
// comando para generar una llave publica y privada via SSH
ssh-keygen

```

memoria del comando: 
***
![comando para generar llaves SSH](http://imagizer.imageshack.us/v2/1024x768q90/661/pdrkhX.jpg)
***