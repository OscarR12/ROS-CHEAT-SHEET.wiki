# Requisitos previos

## $ sudo apt-get install ros-<distro>-ros-tutorials

Primeramente se instala un paquete en ros-tutorials, con el código mostrado arriba, y en mi caso en lugar de <distro> se coloca noetic.

# _Importante: Descripción general rápida de los conceptos del sistema de archivos_

* Paquetes: Los paquetes son la unidad de organización de software del código ROS. Cada paquete puede contener bibliotecas, ejecutables, scripts u otros artefactos.
* Manifiestos (package.xml): Un manifiesto es una descripción de un paquete . Sirve para definir dependencias entre paquetes y para capturar metainformación sobre el paquete como versión, mantenedor, licencia, etc.

# Herramientas del sistema de archivos

## Rospack: $ rospack find [package_name]

[rospack] permite obtener información sobre paquetes. En este tutorial se cubre la opción buscar, que devuelve la ruta al paquete.

Por ejemplo: $ rospack find roscpp
Que devuelve: YOUR_INSTALL_PATH/share/roscpp

En mi caso: /opt/ros/noetic/share/roscpp

## Roscd: $ roscd <package-or-stack>[/subdir]

[roscd] es parte de la suite [rosbash]. Este permite cambiar el directorio ([cd]) directamente a un paquete o una pila.

Por ejemplo: $ roscd roscpp
E imprimimos el directorio con: $ pwd
Este devuelve: YOUR_INSTALL_PATH/share/roscpp

En mi caso: /opt/ros/noetic/share/roscpp
Es lo mismo que el anterior, sin embargo en este caso, ya me encontraba dentro de la carpeta o directorio.

> Tenga en cuenta que, al igual que otras herramientas ROS, solo encontrará paquetes ROS que estén dentro de los directorios enumerados en su [ROS_PACKAGE_PATH]. Para ver qué hay en su [ROS_PACKAGE_PATH], escriba: $ echo $ROS_PACKAGE_PATH







