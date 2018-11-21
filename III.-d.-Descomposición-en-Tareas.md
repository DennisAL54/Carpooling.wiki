* Los estudiantes que cuentan con vehículo para trasladarse desean indicar si tienen espacios disponibles.
  * Se creará una clase estudiante que será extendida por una clase chofer.
  * Para iniciar un viaje este debe indicar sus espacios disponibles primero.
* Los alumnos que requieren transporte quieren registrar su requerimiento.
  * Los pasajeros deben iniciar activando la opción de carpooling.
  * Son agregados a futuros puntos donde los choferes pasarán.
* La aplicación quiere determinar cuales estudiantes estarán en la ruta para que el estudiante-conductor los pueda recoger.
  * Se recorrerá el grafo con los puntos donde habrán estudiantes que han activado la opción de carpooling.
* El conductor quiere seleccionar los pasajeros que trasladará con base a la información que tiene registrada.
  * Se generarán dos tipos de viaje cuando el chofer inicie la aplicación.
  * Dependiendo de esto se calculará la ruta más adecuada para llegar al recinto.
* El sistema quiere calcular la mejor ruta para pasar por los estudiantes para llegar al recinto académico lo más pronto posible.
  * Por medio del algoritmo dijkstra se calculará en el grafo la ruta más corta para luego llegar al recinto.

* Los estudiantes quieren utilizar la aplicación StudentApp para activar la opción de carpooling y que algún estudiante con vehículo pase por ellos.
  *
* Los estudiantes se quieren registrar en el sistema con el perfil de Facebook.
  *
* Los estudiantes quieren registrar su número de carnet con un lector de código de barras del carnet para que no se ingrese de forma manual.
  *
* Los estudiantes quieren seleccionar alguno de los puntos existentes en el mapa para indicar donde viven.
  *
* Los estudiantes quieren habilitar la opción de servicio de carpooling para solicitar que otro estudiante (amigo o cualquiera) pase por ellos.
  *
* La aplicación quiere mostrar el tiempo de espera restante y el desplazamiento en tiempo real del chofer en el mapa para estar atento al viaje.
  *
* La aplicación quiere habilitar la opción de calificar al chofer con una puntuación de 1 a 5 para conocer la satisfacción del usuario con este.
  *
* El estudiante quiere visualizar la calificación promedio que ha recibido de los choferes con los que ha realizado viajes para mejorarla.
  *
* El estudiante quiere ser notificado cuando ha sido agregado como amigo para conocer cual chofer ha sido y visualizar su lista de amigos choferes y la puntuación promedio de cada uno.
  *

* Los estudiantes-choferes quieren utilizar la aplicación DriverApp para obtener la ruta que deben utilizar para trasladarse al recinto de la sede central y para ajustar su viaje para llevar otros estudiantes.
  *
* Los estudiantes-choferes quieren registrarse con el perfil de LinkedIn para registrarse en el sistema.
  *
* Los estudiantes-choferes quieren registrar su número de carnet con un lector de código de barras del carnet para que no se ingrese de forma manual.
  *
* Los estudiantes-choferes quieren seleccionar alguno de los puntos existentes en el mapa para indicar donde viven.
  *
* Los estudiantes-choferes quieren poder agregar amigos utilizando la funcionalidad de leer el código de barras del carnet para poder pasar por ellos cuando se haga un viaje hacia el recinto de la universidad.
  *
* El estudiante-chofer quiere conocer la ruta que debe seguir y el desplazamiento de su vehículo en el mapa en tiempo real para saber su posición con respecto a la sede central.
  *
* El estudiante-chofer, al iniciar el viaje, quiere indicar la cantidad de espacios disponibles que lleva para escoger su modalidad de viaje.
  *
* El estudiante-chofer quiere escoger la modalidad “Viaje sin desvíos” para que el sistema le busque una ruta de viaje donde pueda pasar recogiendo estudiantes sin alterar la ruta previamente establecida.
  *
* El estudiante-chofer quiere escoger la modalidad “Viaje de amigos” para seleccionar los amigos que desea pasar recogiendo mientras el sistema calcula la ruta más corta.
  *
* El estudiante-chofer quiere conocer el tiempo estimado para llegar al recinto de la universidad.
  *
* El estudiante-chofer quiere calificar, al final de cada viaje, a los estudiantes con los que compartió el viaje para que ellos conozcan su calificación.
  *
* El estudiante-chofer quiere visualizar su calificación promedio para conocer como lo han calificado los estudiantes con los que ha compartido viajes.
  *
* El estudiante-chofer quiere visualizar la lista de sus amigos estudiantes para conocer la puntuación promedio de cada uno.
  *

* CarpoolingServer quiere encargarse de gestionar la red de CarpoolingTEC para ser el responsable de toda la lógica dentro del sistema.
  *
* CarpoolingServer quiere crear un mapa para que se utilice en las aplicaciones de DriverApp y StudentApp.
  *
* CarpoolingServer quiere permitir el ingreso de estudiantes y choferes para que puedan utilizar DriverApp y StudentApp.
  *
* CarpoolingServer quiere calcular la ruta más corta para optimizar ambos modos de viaje.
  *
* CarpoolingServer quiere mostrar los 5 estudiantes-choferes con más viajes realizados.
  *