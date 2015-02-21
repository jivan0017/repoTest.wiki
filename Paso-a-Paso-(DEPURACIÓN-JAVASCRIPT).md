como hacer debug en google CHROME

* para activar rápidamente la consola o comúnmente llamada, la herramienta para el desarrollador, 
  se deben de presionar las teclas:  "Ctrl + Alt + i" seguidamente; al activarla se observan varias
  pestañas "Elements, NetWork, Sources... etc" en donde inicialmente nos focaliza en la solapa o 
  pestaña <Console>.

![Imagen depuración](http://imagizer.imageshack.us/v2/1024x768q90/908/xnEjFD.jpg)

* Una vez alli nos dirigimos a la pestaña "Sources" para localizar el archivo JAVASCRIPT que fue
  cargado en la petición de la pagina "LINKEADO desde la pagina HTML en su cabecera" y nos posicionamos
  sobre el metodo o funcion que queramos hacer un BREAK-POINT, lo cual no es mas que un punto de 
  depuración que creamos desde la consola para ver la causa de errores habituales que a simple vista
  no suelen detectarse, se debe tener en cuenta que la función a evaluar sea la primera en ejecutarse, para ello, bastaría con ojear o: abrir el archivo html y mirar que metodo simula el main de java, es como una especie de constructor en javascript el cual lo invocamos de primero.
 
  ![](http://imagizer.imageshack.us/v2/1024x768q90/661/7d1bMY.jpg)

* Luego al tener localizado nuestro archivo JS, nos situamos sobre cualquier parte de nuestro codigo, 
  por lo general,  sobre el metodo o funcion que se menciono anteriormente y presionamos un click sobre el numero         de linea a evaluar:

![](http://imagizer.imageshack.us/v2/1024x768q90/540/2GJ8ZC.jpg)
  una vez hecho esto las teclas Ctrl +F5, hacemos un refresh de la pagina, con los comandos rapidos, en este 
  momento la pagina no se cargara totalmente ya que hemos configurado un breakPoint sobre la linea
  indicada, por lo que para avanzar a la siguiente linea en forma vertical de arriba hacia abajo, basta
  con presionar la tecla F-10 sucesivamente para cuantas lineas queramos avanzar, se pueden visualizar 
  fácilmente sus valores:

![](http://imagizer.imageshack.us/v2/1024x768q90/538/zALbpe.jpg)
