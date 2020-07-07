# Proyecto de Redes y comunicaciones de datos

**Estudiantes:**
Ronald Sancho Madrigal B66666
Graciela Porras Rojas B75923

### Descripción del Proyecto

Para el segundo entregable del proyecto se va a continuar el programa de servidor y cliente FTP, que se elaboró en el primer entregable, a través del lenguaje de programación Java haciendo uso de sockets y de más elementos como threads y librerías para lograr la encriptación de la información. Para continuar con dicho proyecto se va seguir con la misma interfaz en el lado servidor, donde el usuario debe registrarse con su nombre de usuario y contraseña, al efectuar dicha acción se creará una carpeta exclusivamente para ese usuario, en esta se almacenarán archivos mandados por él mediante el cliente. Cabe recalcar que para el manejo de estos datos se va a hacer uso del gestor de bases de datos MySql. Y por el lado del cliente, a través de la interfaz debe iniciar sesión con nombre y contraseña para poder acceder y/o enviar archivos a la carpeta asociada a este, la cual fue creada anteriormente en el servidor.
En esta segunda entrega se va encriptar la información mandada de un lado a otro, para tener un entorno más seguro en el paso de la información, otro aspecto que se va a incorporar en el programa, es que el servidor tiene que preguntar cuáles archivos hay de parte del cliente y si le falta algunos tiene que solicitarlos para guardarlos en la carpeta respectiva de cada cliente ubicada en el servidor.

### Objetivos
1. Investigar sobre el protocolo FTP para un mayor conocimiento sobre la comunicación de datos por medio de la red.
2. Elaborar la conexión Cliente con Servidor utilizando el protocolo FTP a través de sockets en java para el envío y recepción de archivos.
3. Aplicar métodos de encriptación y desencriptación en java, para proteger los datos enviados a través de los sockets 

### Referencias Bibliográficas

Anónimo.(17 junio del 2017). JFileChooser Java Swing [Mensaje en un blog]. Recuperado de: http://acodigo.blogspot.com/2017/06/jfilechooser-java-swing.html

Anónimo.(s.f).Pasar un fichero por socket en java [Mensaje en un blog]. Recuperado de:
http://www.chuidiang.org/java/sockets/fichero_socket/fichero_socket.php

Iba.(15 de diciembre del 2019).How to Encrypt/Decrypt files and byte arrays in Java using AES-GCM [Mensaje en un blog]. Recuperado de: https://nullbeans.com/how-to-encrypt-decrypt-files-byte-arrays-in-java-using-aes-gcm/