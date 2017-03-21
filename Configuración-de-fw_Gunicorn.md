Luego de realizar los comando básicos (startporject, startapp) debemos realizar una configuración en el archivo settings.php que se encuentra dentro del directorio de tu proyecto.

**Configurando las apps de tu proyecto**

En el settings existe una constante APP_INSTALL con la siguiente estructura:
````
define('APP_INSTALL',serialize([
    'fw_Gunicorn.applications.login',
]));
````
en ella colocarás todas las apps que componen tu proyecto. por ejemplo si en mi proyecto tengo una app llamada web_site entonces la constante APP_INSTALL quedaría de la siguiente forma.
````
define('APP_INSTALL',serialize([
    'fw_Gunicorn.applications.login',
    'apps.Website'
]));
````
**NOTA:** fw_Gunicorn por defecto crea las apps con la primera letra en mayúscula, al momento de escribirla en la constante APP_INSTALL debe colocarla como el framework la creo.

**Configurando el nombre de dominio donde se ejecutará tu proyecto**

En el settins.php de tu proyecto está la constante DOMAIN_NAME. Ésta constante define la url que se usará en el explorador web para correr el proyecto. tenga en consideración que está en su local y no hace uso de VirtualHost, es decir su modo de correr el proyecto es: http://localhost/miproyecto, entonces la constante estaria de la siguiente manera:

define('DOMAIN_NAME', 'http://localhost/miproyecto');

Si usted hace uso de VirtualHost el nombre del ServerName es: miproyecto, entonces la constante de DOMAIN_NAME estaría:

define('DOMAIN_NAME', 'http://miproyecto');

en un ambiente de producción la constante seria el nombre del dominio de la página web en cuestión. ejemplo:

define('DOMAIN_NAME', 'http://www.icode.com.ve');


**NOTA:** Si no está haciendo uso de VirtualHost y no está en un ambiente de producción obligatoriamente deberá usar la directriz {STATICFILE_DIR} en el template al momento de incluir archivos css, imagenes y js. ejemplo:
````
<link href="{STATICFILE_DIR}/css/bootstrap.min.css" rel="stylesheet">
<img src="{STATICFILE_DIR}/img/logo_blanco.png">
<script src="{STATICFILE_DIR}/js/jquery.js"></script>````
