# docker-compose-playground

Repository to experiment and learn new things about Docker.

## Examples

- [Example 01](example-01-httpd). Simple Apache HTTP server with bind mount.
- [Example 02](example-02-php-apache). Simple Apache HTTP server with PHP.
- [Example 03](example-03-nginx). Simple Nginx server.
- [Example 04](example-04-nginx-php-fpm). Simple Nginx server with PHP.
- [Example 05](example-05-mysql). Simple MySQL server with a volume.
- [Example 06](example-06-mysql-env). MySQL credentials are set using environment variables in a `.env` file.
- [Example 07](example-07-mysql-phpmyadmin). Two services, one with MySQL and another with phpMyAdmin.
- [Example 08](example-08-healthcheck). MySQL with healthcheck and phpMyAdmin.
- [Example 09](example-09-lamp). LAMP stack, using a custom image for the web server.
- [Example 10](example-10-lamp-networks). LAMP stack, using a custom image for the web server. The web server and the database are in different networks.
- [Example 11](example-11-lemp). LEMP stack.
- [Example 12](example-12-wordpress). WordPress application.
- [Example 13](example-13-moodle). Moodle application.
- [Example 14](example-14-friendlyhello). Flask application.
- [Example 15](example-15-mysql-phpmyadmin-native_password). Two services, one with MySQL and another with phpMyAdmin. MySQL uses `mysql_native_password` instead of `caching_sha2_password` as default authentication plugin.
- [Example 16](example-16-wordpress-networks). WordPress application using different networks for the services.
- [Example 17](example-17-prestashop-manual-https). PrestaShop application using SSL/TLS, installed and configured manually by the user.
- [Example 18](example-18-prestashop-https). PrestaShop application with SSL/TLS, automatically installed and configured using environment variables.
- [Example 19](example-19-flask-https). Flask application using SSL/TLS.
- [Example 20](example-20-nodejs-https). Nodejs application using SSL/TLS.

-------

# PrestaShop

### Se ha creado un nuevo dominio de NoIp.
![NoIp](prestashop/images/dominioNoIp.png)

### Se modifica el archivo .env, añadiendo el nuevo dominio en el campo DOMAIN.
![env](prestashop/images/envModificado.png)

Respecto a docker-compose.yml: Contiene el servicio HTTPS-PORTAL, con el dominio http://prestashop:80.  
![portal](prestashop/images/httpPortal.png)

Dentro del dominio se inicia la instalación de PrestaShop, y se introducen los siguientes datos de la cuenta, y la contraseña de la tienda (#Popi0313):
![datos](prestashop/images/datosCuenta.png)

Al configurar la conexión a la base de datos, se usa el usuario ps_user y la contraseña ps_password, ambos procedentes de los campos MYSQL_USER y MYSQL_PASSWORD del archivo .env:
![conexion](prestashop/images/conexion.png)

Se espera a que el proceso de instalación termine:
![instalacion](prestashop/images/instalacion.png)

Y por último, se termina la instalación:
![instalacionTerminada](prestashop/images/instalacionTerminada.png)

NOTA: No puedo acceder a la tienda debido a la carpeta install. Debo eliminarla.

Enlace de la tienda: https://tiendagenerica.hopto.org/install/index.php 