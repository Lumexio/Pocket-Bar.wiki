guia para usar las rutas y metodos para los "articulos" dentro de  pocket bar api

#### articulo
metodos:
> /create

> ArticuloController@store

este es el metodo para crear los articulos , es un metodo **POST** 
~~falta añadir su payload~~


> /update/{id}

> ArticuloController@update

metodo **PUT**  de actualizacion  enviando los parametros  dentro de : {id} , no se envian como objeto.

> /list

> ArticuloController@index

metodo **GET**  para consultar los articulos que hemos creado.

> /delete/{id}

> ArticuloController@destroy

**DELETE**
envia el id del articulo , para eliminar el articulo , solo envia un id a la vez.

