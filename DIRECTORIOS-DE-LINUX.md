Un directorio es un conjunto de archivos, que a su vez pueden contener otros directorios. Los directorios también poseen permisos, y eso es muy importante para evitar que los usuarios sin experiencia, borren o modifiquen algo que no deban.  
El árbol de directorios nos ayuda a saber dónde se encuentra un archivo.   

Todos los ficheros y directorios de un sistema UNIX cuelgan de un directorio principal llamado "raíz", que se representa como "/". El directorio raíz es la base para todo el arbol de directorios, es allí donde están contenidos todos lo directorios del sistema.  

Cuando el usuario accede a una sesión, Linux "envía" al usuario a su directorio de trabajo, que es su directorio personal (/home/nombre-usuario). En donde el usuario tiene la libertad absoluta para hacer lo que quiera con sus ficheros y directorios ubicados ahí. Sin embargo no podrá hacer todo lo que quiera en el directorio de otro usuario, ya que Linux tiene un sistema de permisos que concede o restringe libertades sobre los directorios y ficheros que hay en Linux.  
 Aunque existe un usuario "root", que sí tiene permiso de hacer cualquier cosa en Linux.  

Saber en qué directorio me encuentro...

Basta con escribir el comando pwd (Print Work Directory).

Ejemplo:

Comando	
Resultado
[felix@localhost felix]$ pwd	/home/felix/
Para cambiar de directorio...

Emplearemos el comando cd (Change Directory)

Ejemplo:

Comando	
Resultado
[felix@localhost Comandos]$ cd /etc	Nos vamos al directorio /etc
Nota: Si simplemente escribimos cd, sin especificar el nombre del directorio, esto será igual que escribir cd /home/nombre-usuario, es decir, me envía a mi propio directorio de trabajo.


El camino o path

En cualquier sistema operativo moderno la estructura de archivos es jerárquica y depende de los directorios. En general la estructura del sistema de archivos se asemeja a una estructura de árbol, estando compuesto cada nodo por un directorio o carpeta, que contiene otros directorios o archivos.

El camino o path de un fichero o directorio es la secuencia de directorios que se ha de recorrer para acceder a un determinado fichero separados por /. Supongamos la estructura de archivos de la siguiente figura:

![](http://grabilla.com/0511d-2ff0bb7c-43b3-4084-ab61-b98914c58239.png)


Existen dos formas del path o camino:

el camino absoluto que muestra toda la ruta a un fichero, /home/luis/Carta.txt.


el path relativo a un determinado directorio, por ejemplo si no encontramos en el directorio /home, el path relativo al fichero Carta.txt es luis/Carta.txt
Para complicar aun más las cosas, todos los directorios contienen dos directorios especiales:

El directorio actual, representado por el punto (.)
El directorio padre, representado por dos puntos (..)  

Estando en el directorio /home/pedro se puede acceder a Carta.txt con /home/luis/Carta.txt (path absoluto) o bien ../luis/Carta.txt (path relativo). En luis como ./Carta.txt o simplemente Carta.txt

Todos el sistema de archivos de Unix tiene un origen único la raíz o root representada por /. Bajo este directorio se encuentran todos los ficheros a los que puede acceder el sistema operativo. Estos ficheros se organizan en distintos directorios cuya misión y nombre son estándar para todos los sistema Unix.

El Sistema Linux tiene un sistema de directorios muy organizado, donde cada uno tiene una función, a continuación se definen dichas funciones:

#/ Raíz  
 del sistema de archivos.

#/bin  
Almacena la mayoría de los programas esenciales del sistema.

#/boot  
Archivos estáticos utilizados por el cargador de arranque(boot-loader) del sistema.

#/dev  
Contiene archivos especiales del sistema, conocidos como controladores de dispositivo (device drivers), los cuales se usan para acceder a los dispositivos del sistema y recursos, como discos duros, modems, memoria, etc.

/dev/hda Disco primario
/dev/hdb Disco esclavo del anterior.
/dev/mouse Se utiliza para la lectura de entrada del mouse.
/dev/hdc Disco primario en otro slot.
/dev/hdd Disco esclavo del segundo slot.
/dev/fd0 Generalmente son los floppy disk.

#/etc  
Este directorio está reservado para los ficheros de configuración y arranque del sistema Linux. En este directorio no debe aparecer ningún fichero binario (programas). Bajo éste deben aparecer otros subdirectorios:

/etc/X11 Ficheros de configuración de X Window.
/etc/skel Ficheros de configuración básica que son copiados al directorio del usuario cuando se crea uno nuevo.
/etc/conf.modules Archivo donde se indica que modulos se anexan al kernel en el momento del boot.
/etc/fstab Instalción de quotas.
/etc/passwd Contiene información sobre los usuarios, como login, nombre y otra información que el administrador quiera agregar.
/etc/shadow Almacena los password en forma encriptada y las fechas de expiración de los mismos.
/etc/services Tabla en la cual se describen los servicios a los que tienen acceso los usuarios y por qué puertos trabajan.
/etc/xinetd .d Archivo para configurar los demonios. 
/etc/rc.d/init.d Contiene información para incializar los demonios. 
/etc/hosts.deny Almacena información para configurar los permisos sobre los servicios que ofrece.
/etc/hosts.allow También información para configurar los permisos sobre los servicios que ofrece.
/etc/sysconfig Almacena archivos de configuraión de del sistema, por ejemplo el idioma, el tipo de teclado.
/etc/inittab Contiene los archivos de booteo (arranque) del sistema.

#/home  
Contiene los directorios personales (casas) de los usuarios. En un sistema recién instalado, no habrá ningún usuario en este directorio.

#/lib  
Estos ficheros contienen código que compartirán muchos programas. En lugar de que cada programa contenga una copia propia de las rutinas compartidas, éstas son guardadas en este fichero. Esto hace que los programas ejecutables sean menores y reduce el espacio usado en disco.

#/mnt  
Punto de montaje. Montar temporalmente otros sistemas de archivos.

#/opt  
Aplicaciones adicionales

#/proc  
Contiene Archivos especiales que o bien reciben o envían información al kernel del sistema. Información asociada con el núcleo que se está ejecutando, para obtener información de recursos utilizados en el sistema (CPU, memoria, swap, dispositivos..) Este directorio es un sistema de archivo virtual, es decir, no existe físicamente en el disco duro, sólo en memoria.

#/root  
Directorio hogar (casa) del administrador del sistema.

#/sbin  
Contiene programas esenciales del sistema, que son únicamente accesibles al administrador (root).

#/tmp  
 Archivos temporales del sistema.

#/usr  
Éste es uno de los directorios más importantes del sistema puesto que contiene los datos, programas y librerías de uso común para todos los usuarios

/usr/bin Herramientas de uso general. Allí también se guardan muchos de los programas ejecutables de Linux.
/usr/doc Documentación general del sistema.
/usr/etc Ficheros de configuración generales. 
/usr/games Juegos y programas educativos.
/usr/include Cabeceras de librerías del lenguaje de programación C.
/usr/info Ficheros de información de GNU.
/usr/lib Librerías generales de los programas.
/usr/local Está diseñado para la personalización local del sistema. Por lo general, gran parte del software local se instala en los subdirectorios de este directorio.
/usr/man Páginas del manual de Linux.
/usr/sbin Programas de administración del sistema.
/usr/share Datos independientes de la arquitectura del sistema.
/usr/share/dict Diccionario de palabras.
/usr/share/doc Documentación variada sobre el software instalado.
/usr/share/man Paginas del manual.
/usr/src Archivos que almacena el códigos fuente de diferentes programas del sistema.

#/var  
Este directorio contiene información temporal de los programas (lo cual no implica que se pueda borrar su contenido)

/var/lib Información variable de configuración.
/var/lock Archivos para bloqueos.
/var/log Contiene archivos bitácora misceláneos. La mayoría de los archivoa bitácora se deben escribir en este directorio o en subdirectorios apropiados, como los siguientes:

lastlog: registro del último acceso de cada usuario.
message: mensajes del sistema desde syslogd.
wtmp: registro de todos los eccesos y salidas.

/var/spool Área para spool (encarrilar) de algunas aplicaciones. Se utilizan para guardar datos que son de manera transitiva, como el correo y las noticias recién recibidas o puestas en cola para transmisión a otro sitio.
/var/spool/mail Archivos de correo de los distintos usuarios.



 ----------------------------------------------------------------------


Windows no admite Windows Server y Windows XP, pe. al mismo tiempo, pero Linux sí que admite tener un Server y otro sistema gráfico a la vez.  


Para ver los archivos que tenemos desde la raíz (root /) ejecutar los comandos:

ls -l / 

![](http://grabilla.com/0511c-5789affd-af8d-42fe-bf51-9fbaa5b9b168.png)  


RESUMEN:  

#**BIN**   
contiene los comandos que están en sistema binario, todo lo que se puede ejecutar (.exe).  
Linux es un UNIX (lenguaje) pero en formato abierto.  
Mac es otro lenguaje Unix pero en formato cerrado.  

#**BOOT**  
contiene los ficheros de arranque del sistema.  

#**DEV**   
Contiene todos los ficheros para gestionar los dispositivos periféricos (teclado, ratón, pantalla ...)  

#**BOOT**  
Para arrancar.

#**ETC**  
Son archivos de configuración.  
Por ejemplo, cuando configuramos un usuario, ETC tiene las indicaciones para que se cree en la carpeta Home.  

#**HOME**  
Es el que alberga los usuarios.

#**LIB*  
Opera como una librería.  

#**MEDIA**  
Gestiona los USB, discos duros extraíbles.  

#**MNT**  
Gestiona ficheros temporales.  

#**PROC**  
Es un sistema donde se albergan los procesos del sistema.  

#**ROOT**  
Es para el administrador.  

#**USR**  
Contiene los programas grandes de usuario (open office, gimp)  

#**VAR**  
Contiene ficheros variables (páginas web, la cola de impresión).




