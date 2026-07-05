### Servidor de correos en Debian 13
1. Actualizar el sistema operativo con:
```
sudo apt update
```
![alt text](./img/image.png)


2. Instalar los paquetes necesarios (dovecot, postfix):
```
sudo apt install postifx dovecot-core dovecot-imapd -y
```
![alt text](./img/image-3.png)


3. Durante la instalación de postifx aparecera una interfaz interactiva para elegir algunas configuraciones de postfix:
* Seleccionar **Internet Site**
![alt text](./img/image-1.png)

* Colocar el dominio que va a utilizar el servidor, en este caso **debian.debian.edu.mx**
![alt text](./img/image-2.png)


4. Una vez instalado se tiene que editar algunos archivos de configuración, el primera se edita con:
```
sudo nano /etc/postfix/main.cf
```
Este es el archivo de configuración de Postfix, aqui se deben editar las líneas:
```
myhostname = debian.debian.edu.mx
mydomain = debian.debian.edu.mx
myorigin = $mydomain
inet_interfaces = all
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
mynetworks = 127.0.0.0/8
```
![alt text](./img/image-4.png)


5. Reiniciar el servicio con:
```
sudo systemctl restart postfix
```
![alt text](./img/image-5.png)


6. Probar con telnet que el servicio este en funcionamiento:
```
telnet localhost 25
```
![alt text](./img/image-6.png)


7. Editar los archivos de configuración de dovecot:
```
sudo nano /etc/dovecot/dovecot.conf
```
* Este archivo debe de tener las líneas:
```
protocols = imap 
!include conf.d/*.conf
```
![alt text](./img/image-7.png)


```
sudo nano /etc/dovecot/conf.d/10-auth.conf
```
* Este archivo debe de tener las líneas:
```
auth_allow_cleartext = no
auth_mechanisms = plain login
```
![alt text](./img/image-8.png)


```
sudo nano /etc/dovecot/conf.d/10-master.conf
```
* Este archivo debe de tener las líneas:
```
inet_listener imap {
  port = 143
}
```
![alt text](./img/image-9.png)


```
sudo nano /etc/dovecot/conf.d/10-mail.conf
```
* Este archivo debe de tener las líneas:
```
mail_driver = maildir
mail_home = /home/%{user | username}
mail_path = ~/Maildir
mail_inbox_path = /var/mail/%{user}
```
![alt text](./img/image-10.png)


8. Reiniciar el servicio de dovecot después de hacer todos los cambios:
```
sudo systemctl restart dovecot.service
```
![alt text](./img/image-11.png)


9. Crear un usuario de prueba para los mensajes:
```
sudo useradd -m usuario_correo
sudo passwd usuario_correo
```
![alt text](./img/image-12.png)


10. Instalar Thunderbird, al iniciar se crea una nueva cuenta de correo, se coloca el nombre del usuario con el que se va a identificar, puede ser el que se quiera colocar, se coloca en la siguiente línea el nombre del usuario @ el dominio del servidor o la IP, en este caso se puso la IP, y en el campo de la contraseña, se coloca la contraseña del usuario creado para las pruebas con los correos:
![alt text](./img/image-13.png)


21. Aparece una opción después de los campos anteriores, que dice, **configuración avanzada**, se da clic ahí para que aparezcan los siguientes campos, el primero se selecciona **IMAP**, el segundo es el dominio o la IP del servidor, el tercero es el puerto, en este caso es **143**, los dos siguientes se dejan tal cual están, el último se coloca nuevamente el usuario @ el dominio o la IP del servidor.  
En el siguiente apartado, se coloca la IP del servidor o su dominio, luego su puerto, que en este caso es el **25**, que hace referencia a **SMPT**, los dos siguientes se dejan tal cual están, el último se coloca nuevamente el usuario @ el dominio o la IP del servidor.  
Al terminar se da clic en Re'test y si todo esta bien aparecerá el mensaje en verde que se ve en pantalla, luego se da clic en Done.
![alt text](./img/image-14.png)


22. Una vez realizado todo, aparecerá de la siguiente manera, ahi se muestra que se ha añadido el nuevo correo a Thunderbird, y presionaremos en la opción que dice, **Write a new message**:
![alt text](./img/image-15.png)


23. Creamos otro usuario y lo añadimos a Thunderbird también para hacer las pruebas.  


24. Finalmente colocamos el correo del otro usuario de pruebas, colocamos el Tema, y redactamos un breve mensaje de prueba, para enviarlo y lo mismo se realizará con el otro usuario verificando que el servidor funciona.
![alt text](./img/image-17.png)

