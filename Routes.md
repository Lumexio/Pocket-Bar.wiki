#### En esta seccion podras encontrar como utilizar las "Rutas"  del propyecto pocket bar api , Routes/api.php


Estas son las rutas para interactuar con los productos :

 		Route::post('/create', 'ArticuloController@store');  Sirve para agregar prodcutos
		
        Route::put('/update/{id}', 'ArticuloController@update');  Sirve para actualizar los productos creados
		
        Route::get('/list', 'ArticuloController@index');  Sirve para mostrar los productos creados 
		
        Route::delete('/delete/{id}', 'ArticuloController@destroy'); sirve para quitar los productos