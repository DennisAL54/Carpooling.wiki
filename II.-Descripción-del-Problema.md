Una universidad tecnológica se enfrenta al problema de disponibilidad de espacios de parqueo en su sede central. Para solucionarlo, se creará una aplicación mobile llamada CarpoolingTEC, la cual ayudará a promover el carpooling entre los estudiantes de dicha universidad y disminuir la cantidad de vehículos en la sede. Esta debe permitir a los estudiantes que tienen vehículo desplazarse a la sede y, durante el trayecto, recoger a otros estudiantes que necesiten transporte hasta el destino. Esta aplicación determinará cuáles estudiantes necesitan ser trasladados, los espacios disponibles de cada auto y la ruta más adecuada para cada conductor.
Esta aplicación está compuesta por tres partes principales:
- Student App: Aplicación para los estudiantes que no tienen vehículo.
- Driver App: Aplicación para los estudiantes que poseen vehículo.
- Carpooling Server: Encargado de gestionar toda la lógica del sistema.

Para comunicar todas las partes, se utilizan tanto archivos XML como JSON. De manera más específica, la información que se envía y se lee mediante el servidor se da en archivos JSON. Por otra parte, toda la información es almacenada en archivos XML.