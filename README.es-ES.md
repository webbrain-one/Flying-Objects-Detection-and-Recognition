

# Flying-Objects-Detection-and-Recognition

### Resumen
En nuestro [artículo](https://drive.google.com/file/d/1Uvw1y5_0kJhcN2HuGcNBxO5zeKJACSOX/view?usp=sharing) proponemos algunas técnicas para detectar
Vehículos Aéreos No Tripulados (UAV), también conocidos como drones, en un
escenario de la vida real, como aeropuertos. Utilizando el conjunto de datos
de Artem Rozantsev (una colección de parches de muestra con drones y sin
drones), intentamos investigar diferentes
enfoques para superar un problema tan desafiante como
identificar objetos voladores en distintos escenarios de fondo
y reconocer si son drones o no.

### Entrenar VGG19
Para entrenar la red como se explica en el artículo, debe descargar el conjunto de datos uav200 desde 
[aquí](https://cvlab.epfl.ch/research/research-unmanned/research-unmanned-detection/ ) y colocar "data" en la
carpeta data (o sus propias muestras). Luego, ejecute el archivo main.py.

### Detectar
Para utilizar la red, divida el video que desea probar en fotogramas jpg y colóquelos en la carpeta video_test.
Luego, ejecute sliding_window.py (cambie los pesos según corresponda para las predicciones, si es necesario). Puede 
descargar nuestros pesos desde [aquí](https://drive.google.com/open?id=1DA5a4oi9HadxAI8UEwWn1mCA0NU1oVnp)

<p align="center"> <img src="videotest.gif" alt=""> </p>
