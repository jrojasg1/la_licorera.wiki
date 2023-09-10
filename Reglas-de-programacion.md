# Reglas globales
* El nombre de las clases deben describir el motivo de la misma.
* El nombre de las variables deben describir el motivo de la misma.
* Las variables deben de estar declaradas en camel case.
* En caso de utilizar constantes declararlos en upper Case (mayúsculas).

# Reglas para routes
* Toda ruta debe de tener asociado un controlador y su método.
* Toda ruta debe retornar una vista.
* No incluir funciones.

# Reglas para controller
* Toda función debe especificar lo que está retornando.
* Toda función o método debe especificar el tipo de dato de cada parámetro. 
* Si es posible solo importar la clase que sea necesaria para evitar sobrecarga.
* Evitar código reutilizable
* Utilizar getters del objeto para traer los datos.
* Utilizar setters del objeto para guardar los datos.
* Evitar utilizar más de una consulta a base de datos dentro de una misma función o método.

# Reglas para modelo
* Todo modelo al principio de la clase debe tener en forma de comentario el nombre del campo y su tipo en base de datos
* Todo modelo debe tener definido getters y setter.
* Toda función o método debe especificar el tipo de dato de cada parámetro.

# Reglas para views
* Para cada clase crear una carpeta para guardar sus respectivas views
* Siempre se debe de implementar el principio de encapsulamiento (get y set).
* Por ningún motivo se debe incluir código php.
* Para linkear Hojas de estilo se debe hacer dentro del archivo layouts/app.blade.php

# Reglas para migrations
* Nombrar los campos de acuerdo a como se encuentren en el modelo de la clase.
