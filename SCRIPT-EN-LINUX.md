![](http://grabilla.com/0511e-3ded9499-f5db-4c0e-9755-a3729df294d0.png)![](http://grabilla.com/0511d-c6079aab-b2d8-4e11-aea0-e5e6613ecb45.png)

![](http://grabilla.com/0511d-c87026fe-6188-4462-9851-cf0884c1f39a.png)

![](http://grabilla.com/0511d-2e982349-2339-4b57-a9cb-731ba89f9390.png)

![](http://grabilla.com/0511d-24de6363-7755-4710-8103-8a6f7371d5c3.png)

![](http://grabilla.com/0511d-26256c7a-ffcf-4256-b803-90bc7517b5e6.png)


SCRIPT PARA DESCARGAR WORDPRESS Y CREAR CARPETA CON CADA WEB QUE QUERAMOS HACER:

![](http://grabilla.com/0511e-19b5d1fb-4909-4666-a7a8-37cbfea89f9c.png)

![](http://grabilla.com/0511e-e58a1635-5631-44a7-8794-7901be9635ec.html)

SCRIPT PARA INSTALAR WORDPRESS, DESCOMPRIMIRLO, CREAR UNA CARPETA CON EL NOMBRE DE LA WEB, ELIMINAR EL ZIP. Y EL WORDPRESS  

![](http://grabilla.com/0511e-211feff3-0706-46c7-aab0-addbd1c8fe41.png)

Comprobamos que nos ha creado una carpeta MISZAPATOS donde ha instalado wordpress descomprimido.

![](http://grabilla.com/0511e-93dbd286-4f35-47cc-8b12-8f82c3ee1082.png)  

# Script para crear Base de Datos
```bash
# Crear Base de datos
echo "creando BD"
pass=`tr -dc A-Za-z0-9 < /dev/urandom | head -c 8 | xargs`
echo $pass

mysql -u root -pPASSWORD << EOF
CREATE DATABASE IF NOT EXISTS $1;
GRANT USAGE ON *.* TO $1@localhost IDENTIFIED BY '$pass';
GRANT ALL PRIVILEGES ON $1.* TO $1@localhost;
FLUSH PRIVILEGES;
EOF
``` 

![](http://grabilla.com/0511e-e3d9bb6e-a747-4332-9170-854a4f274fc4.png)

Si creo otra carpeta nueva de web, cuando ejecuto la script me asignará una contraseña  

![](http://grabilla.com/0511e-ba2d9920-2be9-4721-80ba-fdf331e58e5f.png)   
Buscamos en el navegador nuestra IP seguida de la nueva web.  

![](http://grabilla.com/0511e-3ded9499-f5db-4c0e-9755-a3729df294d0.png)

Hacemos Clic en wordpress  

![](http://grabilla.com/0511e-d5494994-351d-4d13-89bd-3dd7c6e886a7.png)  

![](http://grabilla.com/0511e-494ae82e-f7ab-4e75-83bc-e7c3e16ee571.png)