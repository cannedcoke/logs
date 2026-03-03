logs
====

Sistema centralizado de registro de eventos con arquitectura cliente-servidor desarrollado en Python.

Descripcion
-----------
Implementacion de un servidor de logs que permite recibir, registrar y centralizar eventos provenientes de distintos servicios o procesos. El servidor escucha conexiones entrantes y almacena los registros recibidos. El modulo de servicio se encarga de enviar los eventos al servidor de logs.

Tecnologias
-----------
- Python
- Sockets / comunicacion en red

Estructura
----------
- log_server.py     Servidor que recibe y almacena los registros
- service.py        Servicio que genera y envia eventos al servidor

Como ejecutar
-------------
1. Iniciar el servidor: python log_server.py
2. En otra terminal, ejecutar el servicio: python service.py

Autor
-----
Miqueas Zarate
github.com/cannedcoke
