1. **Interfaces externos**   
Las entradas son los periféricos de un ordenador controlados por un administrador del sistema. Así como la propia máquina y la base de datos necesarias para la implementación de esta aplicación. La salida es una interfaz gráfica de usuario que muestra los videojuegos, los usuarios y las bibliotecas del sistema.

2. **Funciones**   
Definen las acciones fundamentales que deben tener lugar en el software durante la aceptación y procesamiento de la entrada y durante el procesamiento y generación de la salida.

  1. **Estímulo videojuego.**

    1. **Crear videojuego**   
­ **Prioridad**: ​alta.  
­ **Estabilidad**: ​alta.  
­ **Descripción**:​ inserción de un videojuego en el sistema.  
­ **Entrada**:​ nombre videojuego, categorías, calificación, precio.  
­ **Salida**:​ mensaje.  
­ **Origen**:​ operador sistema.  
­ **Destino**:​ sistema.  
­ **Necesita**: ​base de datos de videojuegos.  
­ **Acción**: crea un videojuego con los datos de entrada, le asigna un ID y lo guarda en la base de datos.  
­ **Precondición**: ​no existe un videojuego con ese nombre.  
­ **Postcondición**: ​inserta un videojuego en la base de datos.  
­ **Efectos laterales**: -

     2. **Modificar videojuego**   
­ **Prioridad**: alta.  
­ **Estabilidad**: ​alta.  
­ **Descripción**: ​cambia datos del videojuego.  
­ **Entrada**: ​ID videojuego, datos a modificar.  
­ **Salida**: ​mensaje.  
­ **Origen**:​ operador sistema.  
­ **Destino**:​ sistema.  
­ **Necesita**: base de datos de videojuegos.  
­ **Acción**: modifica uno o varios datos del videojuego, salvo ID.  
­ **Precondición**: ​ID existente.  
­ **Postcondición**:​ los datos del videojuego son modificados.  
­ **Efectos laterales**:  -

     3. **Mostrar videojuegos**   
­ **Prioridad**: ​media.  
­ **Estabilidad**: ​alta.  
­ **Descripción**:​ muestra todos los videojuegos del sistema.  
­ **Entrada**:  
­ **Salida**:​ nombre y categoría de los videojuegos.  
­ **Origen**:​ operador sistema.  
­ **Destino**:​ sistema.  
­ **Necesita**: base de datos.  
­ **Acción**: muestran videojuegos.  
­ **Precondición**: ​videojuegos existentes.  
­ **Postcondición**:​ muestra los videojuegos.  
­ **Efectos laterales**: 

     4. **Mostrar videojuego**   
­ **Prioridad**: media.  
­ **Estabilidad**: ​alta.  
­ **Descripción**:​ mostrar un videojuego del sistema.  
­ **Entrada**:​ ID videojuego.  
­ **Salida**:​ datos del videojuego.  
­ **Origen**:​ operador sistema.  
­ **Destino**:​ sistema.  
­ **Necesita**: base de datos.  
­ **Acción**: muestra un videojuego.  
­ **Precondición**: ​ID ​existente en la base de datos.  
­ **Postcondición**: ​muestra la información del videojuego.  
­ **Efectos laterales**:  

     5. **Eliminar videojuego**   
­ **Prioridad**: ​alta.  
­ **Estabilidad**: ​alta.  
­ **Descripción**:​ borra un videojuego de la base de datos.  
­ **Entrada**:​ ID videojuego.  
­ **Salida**:​ mensaje.  
­ **Origen**:​ operador sistema.  
­ **Destino**:​ sistema.  
­ **Necesita**: base de datos de videojuegos.  
­ **Acción**: elimina un videojuego de la base de datos.  
­ **Precondición**: ​ID ​videojuego existente en la base de datos.  
­ **Postcondición**: eliminación del videojuego de la base de datos.  
­ **Efectos laterales:** ​­ 

  2. **Estímulo usuario**   

     1. **Crear usuario**   
­ **Prioridad**: alta.  
­ **Estabilidad**: ​alta.  
­ **Descripción**:​ dar de alta a un usuario en el sistema.  
­ **Entrada**: nombre, apellidos, nick, email, nombre biblioteca, tipo usuario.  
­ **Salida**:​ mensaje.  
­ **Origen**:​ operador sistema.  
­ **Destino**:​ sistema.  
­ **Necesita**: base de datos.  
­ **Acción**: asigna un ID de usuario, obliga a que se cree una biblioteca y lo añade en la base de datos; el tipo puede ser cliente o desarrollador. Si el tipo es desarrollador, se añade un campo llamado descuento.  
­ **Precondición**: email inexistente y nick inexistente en la base de datos.  
­ **Postcondición**:​se inserta un usuario en el sistema.  
­ **Efectos laterales**: -

     2. **Modificar usuario**   
­ **Prioridad**: alta.  
­ **Estabilidad**: ​alta.  
­ **Descripción**: modifica los datos de un usuario de la base de datos, excepto el tipo.  
­ **Entrada**:​ ID usuario, datos a modificar.  
­ **Salida**:​ mensaje.  
­ **Origen**:​ operador sistema.  
­ **Destino**:​ sistema.  
­ **Necesita**: base de datos.  
­ **Acción**: edita los datos de un usuario y actualiza la base de datos.  
­ **Precondición**: ID de usuario existente en nuestra base de datos y que no se quiera modificar el tipo.  
­ **Postcondición**: se editan los datos de un usuario en el sistema.  
­ **Efectos laterales**: -

     3. **Mostrar usuario**   
­ **Prioridad**: media.  
­ **Estabilidad**: ​alta.  
­ **Descripción**: muestra la información de un usuario de la base de datos.  
­ **Entrada**:​ ID del usuario.  
­ **Salida**:​ datos del usuario.  
­ **Origen**:​ operador sistema.  
­ **Destino**:​ sistema.  
­ **Necesita**: base de datos.  
­ **Acción**: muestra los datos de un usuario.  
­ **Precondición**: ​ID de usuario existente en la base de datos.  
­ **Postcondición**:​muestra de los datos del usuario.  
­ **Efectos laterales**: -

     4. **Mostrar usuarios.**   
­ **Prioridad**: media.  
­ **Estabilidad**: ​alta.  
­ **Descripción**: muestra la información de todos los usuarios de la base de datos.  
­ **Entrada**:​ ­ 
­ **Salida**:​ datos de los usuarios.  
­ **Origen**:​ operador sistema.  
­ **Destino**:​ sistema.  
­ **Necesita**: base de datos.  
­ **Acción**: muestra los datos de los usuarios.  
­ **Precondición**: ​que existan usuarios en la base de datos.  
­ **Postcondición**: ​muestra de los datos de los usuarios.  
­ **Efectos laterales**: -

     5. **Eliminar usuario**   
­ **Prioridad**: alta.  
­ **Estabilidad**: ​alta.  
­ **Descripción**:​ eliminar un usuario del sistema.  
­ **Entrada**:​ ID de usuario.  
­ **Salida**:​ sistema.  
­ **Origen**:​ operador sistema.  
­ **Destino**:​ sistema.  
­ **Necesita**: base de datos.  
­ **Acción**: borra un usuario de la base de datos, incluyendo todas sus bibliotecas.  
­ **Precondición**: ​ID de usuario existente en el sistema.  
­ **Postcondición**:​ se borra ese usuario.  
­ **Efectos laterales**: -

     6. **Buscar desarrolladores con un determinado descuento.**   
­ **Prioridad**: media.  
­ **Estabilidad**: ​alta.  
­ **Descripción**: ​busca a ciertos desarrolladores que tengan el descuento indicado.  
­ **Entrada**:​ descuento.  
­ **Salida**:​ mensaje.  
­ **Origen**:​ operador sistema.  
­ **Destino**:​ sistema.  
­ **Necesita**: base de datos.  
­ **Acción**: busca ciertos desarrolladores en la base de datos.  
­ **Precondición**: -  
­ **Postcondición**: devuelve los desarrolladores que tengan el descuento dado.  
­ **Efectos laterales**: -

  3. **Estímulo biblioteca.**   
     1. **Crear biblioteca.**   
­ **Prioridad**: alta.  
­ **Estabilidad**: ​alta.  
­ **Descripción**: ​crea una biblioteca de videojuegos para un usuario.  
­ **Entrada**:​ ID de usuario, nombre.  
­ **Salida**:​ mensaje.  
­ **Origen**:​ operador sistema.  
­ **Destino**:​ sistema.  
­ **Necesita**: base de datos.  
­ **Acción**: crea una biblioteca vacía de videojuegos del usuario, generando un ID de biblioteca.  
­ **Precondición**: ID de usuario existente en la base de datos y que el nombre no exista.  
­ **Postcondición**: creación de la biblioteca única asociada a la cuenta.  
­ **Efectos laterales**: -

     2. **​Modificar biblioteca.***   
­ **Prioridad**: alta.  
­ **Estabilidad**: ​alta.  
­ **Descripción**:​ cambia la nombre de la biblioteca.  
­ **Entrada**:​ ID usuario, ID biblioteca, nuevo nombre.  
­ **Salida**:​ mensaje.  
­ **Origen**:​ operador sistema.  
­ **Destino**:​ base de datos.  
­ **Necesita**: base de datos.  
­ **Acción**: modifica la nombre de una biblioteca.  
­ **Precondición**: ​ID de usuario e ID de biblioteca existentes en la base de datos.  
­ **Postcondición**: ​actualización de la biblioteca de dicho usuario.  
­ **Efectos laterales**: -

     3. **​Mostrar biblioteca.**   
­ **Prioridad**: media.  
­ **Estabilidad**: ​alta.  
­ **Descripción**: muestra los videojuegos que hay en una biblioteca de un usuario.  
­ **Entrada**:​ ID de usuario, ID de biblioteca.  
­ **Salida**:​ nombre de la biblioteca.  
­ **Origen**:​ operador sistema.  
­ **Destino**:​ sistema.  
­ **Necesita**: base de datos.  
­ **Acción**: muestra la biblioteca de un usuario.  
­ **Precondición**: ID de usuario y biblioteca existentes en la base de datos.  
­ **Postcondición**: ​muestra contenido de la biblioteca dada.  
­ **Efectos laterales**: -

     4. **​Mostrar bibliotecas.**   
­ **Prioridad**: media.  
­ **Estabilidad**: ​alta.  
­ **Descripción**:​ muestra las bibliotecas del usuario.  
­ **Entrada**:​ ID de usuario.  
­ **Salida**:​ nombre de las bibliotecas.  
­ **Origen**:​ operador sistema.  
­ **Destino**:​ sistema.  
­ **Necesita**: base de datos.  
­ **Acción**: muestra las bibliotecas de un usuario.  
­ **Precondición**: ​ID de usuario existente en la base de datos.  
­ **Postcondición**: ​muestra contenido de las bibliotecas.  
­ **Efectos laterales**: -

     5. **​Eliminar biblioteca.**   
­ **Prioridad**: alta.  
­ **Estabilidad**: ​alta.  
­ **Descripción**:​ elimina una biblioteca de usuario.  
­ **Entrada**:​ ID de usuario, ID de la biblioteca.  
­ **Salida**:​ mensaje.  
­ **Origen**:​ operador sistema.  
­ **Destino**:​ sistema.  
­ **Necesita**: base de datos.  
­ **Acción**: elimina una biblioteca de un usuario.  
­ **Precondición**: ID de usuario y biblioteca existentes en la base de datos.  
­ **Postcondición**:​ biblioteca eliminada.  
­ **Efectos laterales**: -

     6. **​Añadir videojuego a una biblioteca.**   
­ **Prioridad**: alta.  
­ **Estabilidad**: ​alta.  
­ **Descripción**:​ añade un videojuego a la biblioteca.  
­ **Entrada**: ID videojuego, ID biblioteca, ID usuario (dueño de la biblioteca).  
­ **Salida**:​ mensaje.  
­ **Origen**:​ base de datos.  
­ **Destino**:​ base de datos.  
­ **Necesita**: base de datos.  
­ **Acción**: inserta el videojuego en la biblioteca destino.  
­ **Precondición**: ID de videojuego e ID de la biblioteca existentes en la base de datos.  
­ **Postcondición**: ​actualización de la biblioteca propia del usuario.  
­ **Efectos laterales**: si la biblioteca pertenece a un desarrollador, el precio del videojuego se reduce un 20% de su valor.

     7. **Borrar un videojuego de una biblioteca.**   
­ **Prioridad**: baja.  
­ **Estabilidad**: ​alta.  
­ **Descripción**:​ borra un videojuego de una biblioteca.  
­ **Entrada**: ID usuario (dueño de la biblioteca), ID biblioteca, ID videojuego.  
­ **Salida**:​ biblioteca del usuario.  
­ **Origen**:​ operador sistema.  
­ **Destino**:​ sistema.  
­ **Necesita**: base de datos.  
­ **Acción**: elimina el videojuego de la biblioteca.  
­ **Precondición**: ​ID de videojuego y biblioteca existentes.  
­ **Postcondición**: ​biblioteca actualizada.  
­ **Efectos laterales**: -

     8. **Buscar bibliotecas con 'n' videojuegos.**   
­ **Prioridad**: media.  
­ **Estabilidad**: ​alta.  
­ **Descripción**: busca las bibliotecas de un usuario que tengan 'n' videojuegos.  
­ **Entrada**:​ ID usuario, número videojuegos.  
­ **Salida**:​ mensaje.  
­ **Origen**:​ operador sistema.  
­ **Destino**:​ sistema.  
­ **Necesita**: base de datos.  
­ **Acción**: busca las bibliotecas en la base de datos que tengan 'n' videojuegos.  
­ **Precondición**: ​ID de usuario existente.  
­ Postcondición:​ devuelve las bibliotecas.  
­ **Efectos laterales**: -

  4. **Estímulo plataformas.**   
     1. **Crear plataforma.**   
­ **Prioridad**: alta.   
­ **Estabilidad**: ​alta.   
­ **Descripción**:​ añade una plataforma al sistema.   
­ **Entrada**:​ tipo.   
­ **Salida**:​ mensaje.   
­ **Origen**:​ operario sistema.   
­ **Destino**:​ sistema.   
­ **Necesita**: base de datos.   
­ **Acción**: asigna un ID único e invariable a la plataforma y la   
añade en la base de datos según su tipo (windows, mac,   
android...).   
­ **Precondición**: ​plataforma inexistente.   
­ **Postcondición**: ​se inserta una plataforma en el sistema.   
­ **Efectos laterales**:    
   
     2. **Modificar plataforma.**   
­ **Prioridad**: alta.   
­ **Estabilidad**: ​alta.   
­ **Descripción**:​ edita el tipo de una plataforma.   
­ **Entrada**:​ ID plataforma y nuevo tipo.   
­ **Salida**:​ mensaje.   
­ **Origen**:​ operario sistema.   
­ **Destino**:​ sistema.   
­ **Necesita**: base de datos.   
­ **Acción**: busca la plataforma en la base de datos, modifica su   
tipo y la guarda en el sistema.   
­ **Precondición**: ​que la plataforma exista.   
­ **Postcondición**: ​actualizar datos de la plataforma concreta.   
­ **Efectos laterales**:    
   
     3. **Mostrar plataforma.**   
­ **Prioridad**: media.   
­ **Estabilidad**: ​alta.   
­ Descripción: ​se muestra una plataforma dado un ID.   
­ **Entrada**:​ ID plataforma.   
­ Salida: se muestran los programas pertenecientes a esa   
plataforma.   
­ **Origen**:​ operario sistema.   
­ **Destino**:​ sistema.   
­ **Necesita**: base de datos.   
­ **Acción**: busca en la base de datos la plataforma requerida.   
­ **Precondición**: ​ID de plataforma existente en la base de datos.   
­ **Postcondición**: ​muestran plataforma.   
­ **Efectos laterales**:    
   
     4. **Mostrar plataformas.**   
­ **Prioridad**: media.   
­ **Estabilidad**: ​alta.   
­ **Descripción**:​ se muestra el tipo y el ID de todas las   
plataformas.   
­ **Entrada**:​ ­   
­ **Salida**:​ datos de la plataformas.   
­ **Origen**:​ operario sistema.   
­ **Destino**:​ sistema.   
­ **Necesita**: base de datos.   
­ **Acción**: busca en la base de datos todas las plataformas.   
­ **Precondición**: ​­   
­ **Postcondición**: ​muestran plataformas.   
­ **Efectos laterales**:    
   
     5. **Eliminar plataforma.**   
­ **Prioridad**: alta.   
­ **Estabilidad**: ​alta.   
­ **Descripción**:​ elimina una plataforma.   
­ **Entrada**:​ ID plataforma.   
­ **Salida**:​ mensaje.   
­ **Origen**:​ operario sistema.   
­ **Destino**:​ sistema.   
­ **Necesita**: base de datos.   
­ **Acción**: se elimina la plataforma de nuestro sistema.   
­ **Precondición**: ​que la plataforma exista.   
­ **Postcondición**: ​plataforma eliminada.   
­ **Efectos laterales**:    
   
     6. **Añadir programa a la plataforma.**   
­ **Prioridad**: alta.   
­ **Estabilidad**: ​alta.   
­ **Descripción**:​ añade un programa a una plataforma.   
­ Entrada: ID de plataforma, ID de programa, tamaño del   
programa en la plataforma.   
­ **Salida**:​ mensaje.   
­ **Origen**:​ operario sistema.   
­ **Destino**:​ sistema.   
­ **Necesita**: base de datos.   
­ **Acción**: Se añade la ID del programa a la plataforma.   
­ **Precondición**: ​IDs existentes.   
­ **Postcondición**: ​programa añadido a la plataforma.   
­ **Efectos laterales**:    
   
     7. **Borrar programa de plataforma.**   
­ **Prioridad**: media.   
­ **Estabilidad**: ​alta.   
­ **Descripción**:​ Borra programa de una plataforma.   
­ **Entrada**:​ ID plataforma, ID programa.   
­ **Salida**:​ mensaje.   
­ **Origen**:​ operario sistema.   
­ **Destino**:​ sistema.   
­ **Necesita**: base de datos.   
­ **Acción**: se elimina el ID de programa de la plataforma.   
­ **Precondición**: ​IDs existentes.   
­ **Postcondición**: ​programa eliminado de la plataforma.   
­ **Efectos laterales**:    
   
  5. **Estímulo clasificación.**   
     1. **Crear clasificación.**   
­ **Prioridad**: alta.   
­ **Estabilidad**: ​alta.   
­ **Descripción**:​ se añade una clasificación al sistema.   
­ **Entrada**:​ dificultad.   
­ **Salida**:​ mensaje.   
­ **Origen**:​ operador sistema.   
­ Destino: ​sistema.   
­ **Necesita**: base de datos.   
­ **Acción**: crea una nueva clasificación, le asigna un ID único y   
­ Precondición: que no exista una clasificación con los mismos   
­ **Postcondición**: ​se añade la clasificación en la base de datos.   
­ **Efectos laterales**:    
lo inserta en la base de datos.   
valores.   
   
     2. **Modificar clasificación.**   
­ **Prioridad**: alta.   
­ **Estabilidad**: ​alta.   
­ **Descripción**:​ modifica la dificultad de una clasificación.   
­ **Entrada**:​ ID de la clasificación, nueva dificultad.   
­ **Salida**:​ mensaje.   
­ **Origen**:​ operador sistema.   
­ **Destino**:​ sistema.   
­ **Necesita**: base de datos.   
­ **Acción**: modifica la clasificación en la base de datos.   
­ **Precondición**: ​clasificación existente.   
­ **Postcondición**: ​clasificación modificada.   
­ **Efectos laterales**:    
   
     3. **Mostrar clasificación.**   
­ **Prioridad**: media.   
­ **Estabilidad**: ​alta.   
­ **Descripción**:​ muestra los datos de los programas que poseen   
esa clasificación.   
­ **Entrada**:​ ID de la clasificación.   
­ Salida: ​datos de la clasificación.   
­ **Origen**:​ operario sistema.   
­ **Destino**:​ sistema.   
­ **Necesita**: base de datos.   
­ **Acción**: busca en la base de datos la clasificación requerida.   
­ **Precondición**: ​clasificación existente.   
­ **Postcondición**: ​muestra la clasificación.   
­ **Efectos laterales**:    
   
     4. **Mostrar clasificaciones.**   
­ **Prioridad**: media.   
­ **Estabilidad**: ​alta.   
­ **Descripción**:​ muestra todas las clasificaciones del sistema.   
­ **Entrada**:​ ­   
­ Salida: ​datos de las clasificaciones.   
­ **Origen**:​ operario sistema.   
­ **Destino**:​ sistema.   
­ **Necesita**: base de datos.   
­ **Acción**: busca en la base de datos las clasificación.   
­ **Precondición**: ​­   
­ **Postcondición**: ​muestra las clasificación.   
­ **Efectos laterales**:    
   
     5. **Eliminar clasificación.**   
­ **Prioridad**: alta.   
­ **Estabilidad**: ​alta.   
­ **Descripción**:​ elimina la clasificación.   
­ **Entrada**:​ ID de la clasificación.   
­ Salida: ​mensaje.   
­ **Origen**:​ operario sistema.   
­ **Destino**:​ sistema.   
­ **Necesita**: base de datos.   
­ **Acción**: borra la clasificación de la base de datos.   
­ **Precondición**: ​que la clasificación exista.   
­ **Postcondición**: ​elimina la clasificación de la base de datos.   
­ **Efectos laterales**:    
   
  6. **Estímulo programas.**   
     1. **Crear programa.**   
­ **Prioridad**: alta.   
­ **Estabilidad**: ​alta.   
­ **Descripción**:​ añade un programa al sistema.   
­ Entrada: nombre, versión, requisitos, funcionalidad, precio,   
­ **Salida**:​ mensaje.   
­ **Origen**:​ operario sistema.   
­ **Destino**:​ sistema.   
­ **Necesita**: base de datos.   
­ **Acción**: asigna un ID al programa, obliga a que le asigne una   
tipo de programa(pago o alquiler).   
plataforma además de una clasificación y lo añade en la base   
de datos.   
­ **Precondición**: ​que el programa no exista.   
­ **Postcondición**: ​se crea el programa en el sistema.   
­ **Efectos laterales**:    
   
     2. **Modificar programa.**   
­ **Prioridad**: alta.   
­ **Estabilidad**: ​alta.   
­ **Descripción**:​ modifica los datos de un programa.   
­ **Entrada**:​ ID del programa y datos a modificar.   
­ Salida: ​mensaje.   
­ **Origen**:​ operario sistema.   
­ **Destino**:​ sistema.   
­ **Necesita**: base de datos.   
­ **Acción**: modifica el programa en la base de datos.   
­ **Precondición**: ​que el programa exista.   
­ **Postcondición**: ​programa modificado.   
­ **Efectos laterales**:    
   
     3. **Mostrar programa.**   
­ **Prioridad**: media.   
­ **Estabilidad**: ​alta.   
­ **Descripción**:​ muestra la información de un programa.   
­ **Entrada**:​ ID programa.   
­ **Salida**:​ información del programa.   
­ **Origen**:​ operario sistema.   
­ **Destino**:​ sistema.   
­ **Necesita**: base de datos.   
­ **Acción**: busca en la base de datos el programa requerido.   
­ **Precondición**: ​programa existente.   
­ **Postcondición**: ​muestra el programa.   
­ **Efectos laterales**:    
   
     4. **Mostrar programas.**   
­ **Prioridad**: media.   
­ **Estabilidad**: ​alta.   
­ **Descripción**:​ muestra información de todos los programas.   
­ **Entrada**:​ ­   
­ **Salida**:​ información de todos los programas.   
­ **Origen**:​ operario sistema.   
­ **Destino**:​ sistema.   
­ **Necesita**: base de datos.   
­ **Acción**: busca en la base de datos todos los programas.   
­ **Precondición**: ​­   
­ **Postcondición**: ​muestra todos los programas.   
­ **Efectos laterales**: 

     5. **Eliminar programa.**   
­ **Prioridad**: alta.  
­ **Estabilidad**: ​alta.  
­ **Descripción**:​ elimina un programa del sistema.  
­ **Entrada**:​ ID del programa.  
­ **Salida**:​ mensaje.  
­ **Origen**:​ operario sistema.  
­ **Destino**: ​sistema.  
­ **Necesita**: base de datos.  
­ **Acción**: borra el programa de la base de datos, en cascada para eliminar, si existieran, las referencias en las plataformas que contengan este programa.  
­ **Precondición**: ​que el programa exista.  
­ **Postcondición**: ​elimina el programa de la base de datos.  
­ **Efectos laterales**: 

3. **Requisitos de rendimiento**   
  La aplicación requiere de la máquina virtual de Java y sus bibliotecas estándar, como la de Swing que nos sirve para mostrar la interfaz gráfica.   
  Para la parte de JPA necesita también EclipseLink.

4. **Requisitos lógicos de la base de datos**   
  #####Modelo del dominio
  ![Modelo del dominio](https://github.com/hecoding/SpielBox/blob/master/Modelo_del_dominio.png)
  * Versión inicial: Existen tres entidades, **Usuario** ​y **Biblioteca** ​tienen una relación 1 a n, y **Biblioteca** ​y **Videojuego** tienen una relación n a m, de la cual existe un atributo que es la **Copia**​. La clase **Usuario** tiene dos entidades especializadas, **Desarrollador** ​y **Cliente**​.

  * Versión avanzada: Existen tres entidades, **Plataforma** y **Programa** tienen una relación n a m y un atributo de la relación llamado **Espacio Total**​, y **Programa** ​y **Clasificación** ​tienen una relación 1 a n. La clase **Programa**​ tiene dos entidades especializadas, **Pago** ​y **Alquiler​**.

5. **Restricciones de diseño**   
  Se ajusta al estándar IEEE STD 830 1998 para realizar el diseño. El hardware utilizado sería ordenadores para construir el código. Desde un punto realista serían necesarios uno o varios servidores para poder ofrecer el servicio.

6. **Atributos del sistema software**   
  Portabilidad: Sería necesaria la instalación de la aplicación en la máquina.   
  El sistema debe poseer garantías de fiabilidad y seguridad. No debe interferir con el buen funcionamiento del pc del usuario y debe tener una estabilidad correcta para hacer posible su uso.   
  Para el mantenimiento se han añadido unas funciones sencillas para la actualización de productos así como su control por parte del administrador.