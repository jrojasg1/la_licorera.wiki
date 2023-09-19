# Instalacion
Para correr esta aplicacion de forma local se esta usando XAMPP, para su instalacion se debe descargar este repositorio y ponerlo en la carpeta _htdocs_ del programa y fianlmente correr composer install y en la consola del repositorio correr los comandos _composer install_ y _php artisan storage:link_

# Crear la BD
Para crear la base de datos tenemos que ejecutar XAMPP e iniciar el servicio de SQL y Apache que este ofrece meterse al phpMyAdmin y crear una base de datos con un nombre cualquiera (Noata este paso es opcional pues en caso de no detectar una base de datos con ese nombre te la creara de forma automatica), ahora vamos al archivo _.env_ en el cual vamos a poner el nombre de nuestra base de datos y nuestro usuario y contraseña de phpMyAdmin y posteriormente vamos a la consola del repositorio y corremos el comando _php artisan migrate_ (aqui es donde si te saltaste el paso anterior va a salir el mensaje para crear la Base de datos)

# Ejecutar el programa 
Para ejecutar el programa ir a la consola del repositorio y correr el comando _php artisan serve_  este al terminar de ejecutarse te dará una dirección IP, ponla en tu navegador y ahí encontraras la vista de usuario inicial , para la vista de usuario administrador entrar a esa misma dirección pero añadiendole /admin

# Anotaciones
1.  El panel de administrador solo estará disponible si accedes a este como un usuario administrador

2.  actualmente no hay forma de cambiar desde la aplicación el tipo de usuario, esto se debe hacer directamente en la BD
