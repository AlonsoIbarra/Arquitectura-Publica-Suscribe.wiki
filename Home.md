# Health Monitoring Simulator

Tecnologías implementadas: RabbitMQ 2.0
Lenguaje de implementación: Python 2.7
Sistema operativo en el que se implemento: Fedora 23 / Ubuntu 14.04

## Requisitos Previos

Realizar antes de la ejecución del código

Antes de ejecutar el código es necesario realizar las siguientes configuraciones:

Instalar Erlang
Instalar RabbitMQ
Instalar pika
Instalar Erlang

### Fedora

Para instalar Erlang primero debemos agregar el repositorio donde se encuentra el código fuente de Erlang:
wget https://packages.erlang-solutions.com/erlang-solutions-1.0-1.noarch.rpm
después es necesario obtener los paquetes necesarios para la instalación:
rpm -Uvh erlang-solutions-1.0-1.noarch.rpm
y al final ejecutamos el comando indicado para realizar la instalación de Erlang:
sudo dnf install erlang

### Ubuntu

Para instalar Erlang debemos descargar el paquete indicado de la página oficial de Erlang accediendo a la siguiente dirección:
https://www.erlang-solutions.com/resources/download.html
después hacemos doble clic sobre el archivo .deb que descargamos y lo instalamos utilizando el Centro de software de ubuntu

## Instalar RabbitMQ

### Fedora

Para instalar RabbitMQ deberemos dirigirnos a la página oficial de RabbitMQ: https://www.rabbitmq.com/install-rpm.html descargar e instalar el paquete rpm tal cual se realizo en al instalar Erlang.
Una vez instalado RabbitMQ en nuestro sistema, deberemos configurarlo para habilitar la interfaz de administración desde el navegador utilizando el siguiente comando: sudo rabbitmq-plugins enabled rabbit_management.

### Ubuntu

Para instalar RabbitMQ deberemos dirigirnos a la página oficial de RabbitMQ: https://www.rabbitmq.com/download.html, descargamos el paquete .deb para nuestra distribución y lo instalamos utilizando el Centro de software de ubuntu

## Instalar pika

Para instalar pika antes debemos instalar PIP desde la siguiente liga https://bootstrap.pypa.io/get-pip.py, lo descargamos y ejecutamos sudo python get-pip.py, ésto nos permitirá a través del uso del comando pip instalar cualquier paquete y utilizarlo dentro de nuestro código Python. Para los ejemplos de Health Monitoring Simulator es necesario instalar el paquete de pika que contiene todo lo necesario para conectarse con RabbitMQ, para instalarlo debemos ejecutar el siguiente comando sudo pip install pika.

Listo ahora podemos descargar y ejecutar nuestro ejemplo Health Monitoring Simulator
