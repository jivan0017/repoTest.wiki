# BRANCHES
[Volver al menu principal ](Memorias de un aprendiz de   GIT)
***
* las RAMAS en GIT se crean facilmente, son utiles pero exige que sean muy bien administradas por quien las crea, es importante definir un nombre descriptivo a tal objetivo, ej:  "branch-pre-produccion",  "branchTestingGroup", etc
```java
  git branch "nombreRama"
```



***
##Imagen que ilustra  la creacion de un branch:
![ver definicion de las ramas remotas](http://imagizer.imageshack.us/v2/1024x768q90/908/B6UEPq.jpg)
### Imagen 01. Crear ramas.

***
* ) Para ingresar a la RAMA creada previamente, basta con colocar:

```java
   // accediendo a la RAMA
  git checkout nombreRama
```


***
#VISUALIZAR DETALLES SOBRE CONEXIONES REMOTAS
* ) bastaria entonces ejecutar el siguiente comando para ver una descripcion de que repositorio remoto
    tendremos conectado 


```java
// comando para mostrar los detalles de la conexion
git remote show origin
```

