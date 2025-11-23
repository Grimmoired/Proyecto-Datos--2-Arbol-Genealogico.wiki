El desarrollo del proyecto permitió reforzar una gran variedad de aprendizajes técnicos y académicos relevantes a los objetivos del curso, entre los más significativos se encuentran:

**1. Implementación de grafos aplicados al mundo real**

Aunque los árboles genealógicos son jerárquicos su implementacion suele implicar relaciones múltiples, por ejemplo, un hijo puede tener dos padres o diferentes ramificaciones por matrimonio.

Representar estas relaciones con un grafo dirigido acíclico resultó ser la mejor solución para soportar casos reales sin inconsistencias ni ciclos, ya que esto hizo posible aplicar conceptos clave como lo son los recorridos por anchura, validación de ancestría para evitar ciclos, implementacion de listas de adyacencia optimizadas y relaciones bidireccionales controladas (por ejemplo pareja ↔ pareja).

**2. Diseño de modelos orientados a objetos**

Se desarrolló una clase Person para representar distintos atributos tales atributos como:
- Nombre y Apellido.
- Cedula
- Fotografía.
- Coordenadas geográficas.
- Fecha de nacimiento y defunción (Si aplica).
- Relaciónes de pareja o parentesco.

Este modelo fue esencial para conectar la lógica del grafo con la representación visual del arbol y el mapa.

**3. Representación visual dinámica con WPF**

Fue posible familiarizarse con el Framework de interfaz visual conocido como Windows Presentation Foundation (WPF), el cual permitio facilitar las siguientes tareas:

- Creación de nodos graficados con imágenes, bordes y texto.
- Renderizado de líneas para conectar padres, hijos y parejas, los cuales debian de ser facilmente modificables en base a los atributos de los nodos.
- Posicionamiento automático de los nodos en el panel de vista de arbol mediante cálculos recursivos.
. Interactividad con los nodos mediante selección con clic, la cual debia de mostrar los atributos del nodo y permitir la modificacion de estos.

Gracias a este framwork fue posible lograr la construccion de un sistema visual en el que los cambios se veian reflejados en tiempo real, sin la necesidad de reiniciar la aplicacion para ver reflejadas las modificaciones.

**4.Uso de transformaciones geográficas**

Para calcular las distancias geograficas entre los miembros de familia se requirio familiarizarse con el modulo de geolocalisacion de Haversine, ya que este es el método estándar para medir kilómetros entre dos coordenadas GPS.

![alt](https://user-images.githubusercontent.com/2789198/27240436-e9a459da-52d4-11e7-8f84-f96d0b312859.png)

El uso de este modulo permitió:
- Generar un grafo de distancias reales entre cualesquiera 2 puntos del mapa.
- Mostrar distancias entre los nodos seleccionados.
- Calcular estadísticas como distancia máxima, mínima y promedio.

**5. Guardado de datos mediante archivos JSON**

Ante la necesidad de implementar una manera de guardar los datos de arboles creados era necesario dar con un formato que se acoplara a las caracteristicas de la tarea, en este caso los archivos .json terminaron siendo los adecuados para el trabajo.

Estos fueron empleados para:
- Guardar toda la información de los nodos en archivos .json.
- Volver a cargar los datos de forma estructurada.
- Mantener estructura, coordenadas y relaciones.

De este modo se garantiza la portabilidad y continuidad del trabajo del usuario, lo cual seria una caracteristica esencial si se tratara de un software de uso profesional.

**6. Experiencia completa de ciclo de software**

En general, el proyecto permitio familiarizarse con varios conceptos esenciales de los ciclos de desarollo de software, entre ellos:
- Análisis de requerimientos.
- Diseño modular.
- Implementación orientada a objetos.
- Visualización interactiva.
- Depuración y mejora continua.
- Documentación profesional de entrega.