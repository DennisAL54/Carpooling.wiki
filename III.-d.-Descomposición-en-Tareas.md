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
  * Se creará la interfaz de StudentApp para el uso del estudiante pasajero.
* Los estudiantes se quieren registrar en el sistema con el perfil de Facebook.
  * Al inicio se implementrá el uso del perfil personal de Facebook para tomar los datos del estudiante.
* Los estudiantes quieren registrar su número de carnet con un lector de código de barras del carnet para que no se ingrese de forma manual.
  * Se implementará el uso de un lector de codigo de baras para leer el carnet.
  * Se tomará el numero de carnet para guardarlo con su información personal.
* Los estudiantes quieren seleccionar alguno de los puntos existentes en el mapa para indicar donde viven.
  * Se crearán una cantidad previamente definida de puntos que podrán ser escogidos.
  * Al registrarse habrá una opción para seleccionar uno de estos, sin repetir.
* Los estudiantes quieren habilitar la opción de servicio de carpooling para solicitar que otro estudiante (amigo o cualquiera) pase por ellos.
  * Habrá un boton siempre que se inicie la aplicación para que su ubicación se haga visible para ser tomado en cuenta.
* La aplicación quiere mostrar el tiempo de espera restante y el desplazamiento en tiempo real del chofer en el mapa para estar atento al viaje.
  * Se generará un tiempo definido que se tomará en cuenta por el desplazamiento que dará el chofer.
* La aplicación quiere habilitar la opción de calificar al chofer con una puntuación de 1 a 5 para conocer la satisfacción del usuario con este.
  * Al finalizar el viaje, saldrá una opción para poner una calificación al chofer.
  * Esta será guardada y se generará un nuevo promedio con las calificaciones anteriores recibidas.
* El estudiante quiere visualizar la calificación promedio que ha recibido de los choferes con los que ha realizado viajes para mejorarla.
  * Habrá un boton que mostrará la calificación del estudiante.
* El estudiante quiere ser notificado cuando ha sido agregado como amigo para conocer cual chofer ha sido y visualizar su lista de amigos choferes y la puntuación promedio de cada uno.
  * Se generará una notificación cuando se es agregado como amigo.
  * Se mostrará el nombre del chofer y su puntución.
  * Será guardado en su lista de amigos.
  * En la lista se podrán ver los nombres y sus puntuaciones correspondientes.

* Los estudiantes-choferes quieren utilizar la aplicación DriverApp para obtener la ruta que deben utilizar para trasladarse al recinto de la sede central y para ajustar su viaje para llevar otros estudiantes.
  * Se creará la clase chofer que extenderá estudiante.
  * Al iniciar esta se calculará la ruta.
* Los estudiantes-choferes quieren registrarse con el perfil de LinkedIn para registrarse en el sistema.
  * Se implementará el uso del perfil de LinkedIn del chofer para su registro y así tomar sus datos.
* Los estudiantes-choferes quieren registrar su número de carnet con un lector de código de barras del carnet para que no se ingrese de forma manual.
  * Con el lector de codigo de barras ya implementado, se utilizará para leer el carnet del chofer.
  * Se tomará su carnet y se guardará en su registro.
* Los estudiantes-choferes quieren seleccionar alguno de los puntos existentes en el mapa para indicar donde viven.
  * Al igual que el pasajero, con los puntos previamente definidos, el chofer, al registrarse, deberá escoger un putno como su ubicación.
* Los estudiantes-choferes quieren poder agregar amigos utilizando la funcionalidad de leer el código de barras del carnet para poder pasar por ellos cuando se haga un viaje hacia el recinto de la universidad.
  * Con el lector de codigo de barras, habrá una opción para agregar amigos con su carnet al ser leido por este.
  * Será guardado en su lista de amigos.
  * El otro, será notificado.
* El estudiante-chofer quiere conocer la ruta que debe seguir y el desplazamiento de su vehículo en el mapa en tiempo real para saber su posición con respecto a la sede central.
  * Se calculará la ruta por medio del grafo.
  * El algoritmo dijkstra mostrará el camino más rápido a la sede.
* El estudiante-chofer, al iniciar el viaje, quiere indicar la cantidad de espacios disponibles que lleva para escoger su modalidad de viaje.
  * Al inicio de la aplicación, cada vez que se iniciará un viaje, habrá un espacio para indicar la cantidad de espacios.
  * La ruta se basará en estos espacios para obtener a sus pasajeros.
* El estudiante-chofer quiere escoger la modalidad “Viaje sin desvíos” para que el sistema le busque una ruta de viaje donde pueda pasar recogiendo estudiantes sin alterar la ruta previamente establecida.
  * Se creará la opción para escoger esta modalidad al inicio de la aplicación, antes de iniciar el viaje.
  * Se modificará el algoritmo para que busque el tipo de ruta deseada.
* El estudiante-chofer quiere escoger la modalidad “Viaje de amigos” para seleccionar los amigos que desea pasar recogiendo mientras el sistema calcula la ruta más corta.
  * Se creará la opción para escoger esta modalidad al inicio de la aplicación, antes de iniciar el viaje.
* El estudiante-chofer quiere conocer el tiempo estimado para llegar al recinto de la universidad.
  * Con los tiempos ya establecidos, se sumará la distancia por recorrer para mostrar el timepo total.
* El estudiante-chofer quiere calificar, al final de cada viaje, a los estudiantes con los que compartió el viaje para que ellos conozcan su calificación.
  * Aparecerá al final del viajes una lista con los pasajeros y un espacio para ponerles una calificaión a cada uno.
* El estudiante-chofer quiere visualizar su calificación promedio para conocer como lo han calificado los estudiantes con los que ha compartido viajes.
  * Habrá un boton para conocer su calificación.
* El estudiante-chofer quiere visualizar la lista de sus amigos estudiantes para conocer la puntuación promedio de cada uno.
  * Habrá un botón para que sea mostrada la lista de nombres de sus amigos y su respectiva calificación.

* CarpoolingServer quiere encargarse de gestionar la red de CarpoolingTEC para ser el responsable de toda la lógica dentro del sistema.
  * Toda la logica será manejada por el servidor.
  * En la interfaz se interactura con este por medio de archivos JSON.
  * Toda la información que se necesite guardar será por medio de archivos XML.
* CarpoolingServer quiere crear un mapa para que se utilice en las aplicaciones de DriverApp y StudentApp.
  * Se crearán una serie de puntos predefinidos que serán donde los estudiantes podrán escoger su localidad.
  * Será implementado como un grafo.
* CarpoolingServer quiere permitir el ingreso de estudiantes y choferes para que puedan utilizar DriverApp y StudentApp.
  * Por medio de la interfaz de l aaplicación los estudiantes interacturan con los métodos del servidor.
* CarpoolingServer quiere calcular la ruta más corta para optimizar ambos modos de viaje.
  * Algoritmos recorrerán el grafo para determinar las rutas.
* CarpoolingServer quiere mostrar los 5 estudiantes-choferes con más viajes realizados.
  * De la lista de estudiantes registrados, se compararán la cantidad de viajes de todos y se mostrará, por medio de un boton, estos 5 choferes.