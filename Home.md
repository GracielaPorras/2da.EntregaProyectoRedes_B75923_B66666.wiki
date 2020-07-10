# Proyecto de Redes y comunicaciones de datos

**Estudiantes:**
Ronald Sancho Madrigal B66666
Graciela Porras Rojas B75923

### Descripción del Proyecto

El segundo proyecto se elaboró en el lenguaje de programación Java haciendo uso de sockets y librerías para lograr la encriptación de la información. La interfaz que se realizó en la parte del servidor permite que el usuario se registre con el nombre de usuario y contraseña, así creando una carpeta exclusivamente para este. Y en la interfaz de usuario por el lado del cliente, se debe iniciar sesión con nombre y contraseña, una vez inicie sesión el servidor va a realizar una consulta para saber cuáles archivos hay de parte del cliente y si le falta algunos tiene que solicitarlos para guardarlos en la carpeta respectiva de cada cliente ubicada en el servidor. Además, se va a tomar una medida de seguridad para el envío de archivos, por lo cual, se va a implementar un mecanismo de encriptación.

### Objetivos

1. Aplicar métodos de encriptación y desencriptación en java, para proteger los datos enviados a través de los sockets.
2. Modificar el cliente FTP para que apunte a una carpeta fija en el equipo del usuario y verifique los archivos que han cambiado en dicha carpeta para realizar la transferencia al servidor.

### Referencias Bibliográficas

Anónimo.(17 junio del 2017). JFileChooser Java Swing [Mensaje en un blog]. Recuperado de: http://acodigo.blogspot.com/2017/06/jfilechooser-java-swing.html

Anónimo.(s.f).Pasar un fichero por socket en java [Mensaje en un blog]. Recuperado de:
http://www.chuidiang.org/java/sockets/fichero_socket/fichero_socket.php

Iba.(15 de diciembre del 2019).How to Encrypt/Decrypt files and byte arrays in Java using AES-GCM [Mensaje en un blog]. Recuperado de: https://nullbeans.com/how-to-encrypt-decrypt-files-byte-arrays-in-java-using-aes-gcm/