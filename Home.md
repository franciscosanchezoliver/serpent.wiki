# Welcome to the serpent wiki!

En este documento describen los pasos para instalar las herramientas necesarias para poder ejecutar un proyecto Selenium en una máquina CentOS 7 sin interfaz gráfica.

## JDK 1.8
Se ha instalado todos los paquetes jdk con el siguiente comando:
yum install -y java-1.8.0-openjdk*

## Xvfb
Es un servidor X11 que ejecuta todas las operaciones gráficas en memoria, sin mostrar nada por pantalla. Desde el punto de vista del cliente, Xvfb actúa exactamente como cualquier otro servidor, sirviendo las peticiones y enviando excepciones y errores habituales, solo que no sale nada por ninguna pantalla. Este servidor virtual no requiere que la máquina tenga ningún dispositivo gráfico. Tan solo es necesario una capa de red.

`yum install -y xorg-x11-server-Xvfb-.x86_64`

*Ayuda: https://serverfault.com/questions/344793/install-xvfb-via-yum-yum-repository-for-xvfb
Si el nombre del paquete ha cambiado y no es exactamente xorg-x11-server-Xvfb… entonces puede utilizar el comando yum `search xvfb`

## Selenium Server
Selenium Server es un jar. Por lo que lo descargamos:
`wget http://selenium-release.storage.googleapis.com/2.53/selenium-server-standalone-2.53.0.jar`
Lo movemos a /opt/selenium-selenium-server-standalone.jar (si es que lo queremos ahí):
`mv selenium-server-standalone-2.53.0.jar /opt/selenium-server-standalone.jar`

## Firefox
Descargamos firefox:
`wget http://ftp.mozilla.org/pub/firefox/releases/57.0.1/linux-x86_64/es-ES/firefox-57.0.1.tar.bz2`
Descomprimimos el archivo descargado:
`tar -xvf firefox-57.0.1.tar.bz2`
Movemos la carpeta descomprimida a /usr/local/firefox (si es aquí donde queremos)
`mv firefox /usr/local/firefox `
Creamos un enlace simbólico para poder ejecutar firefox:
` ln -s /usr/local/firefox/firefox  /usr/local/bin/firefox `

## Geckodriver
Descargamos Geckodriver:
`https://github.com/mozilla/geckodriver/releases/download/v0.21.0/geckodriver-v0.21.0-linux64.tar.gz`
Descomprimimos el archivo:
`tar -xvf geckodriver-v0.21.0-linux64.tar.gz`
Movemos el ejecutable a /usr/local/bin/geckodriver (si es que queremos colocarlo aquí):
`mv geckodriver /usr/local/bin/geckodriver `

