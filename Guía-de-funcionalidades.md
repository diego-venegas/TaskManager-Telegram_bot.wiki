Por medio de la interacción con el bot, los usuarios pueden administrar de manera fácil e interactiva sus tareas pendientes. Actualmente el bot cuenta con las siguientes funcionalidades:

# Agregar tarea
Es posible agregar una tarea pendiente a la lista de tareas mantenida por el bot mediante el comando `/Crear`. La secuencia es la siguiente:
1. Se ingresa el comando `/Crear` en el chat del bot.
2. Se ingresa el nombre de la tarea a agendar. El nombre de cada tarea debe ser de largo mínimo de 4 caracteres y ser único, de lo contrario, el bot pedirá ingresar otro nombre para la tarea.
3. Se ingresa la descripción de la tarea. La descripción de la tarea debe ser de largo mínimo de 4 caracteres, de lo contrario, el bot pedirá ingresar otra descripción para la tarea. 
4. Se ingresa la fecha de la tarea. La fecha debe tener formato DD/MM/AAAA hh:mm y ser mayor a la fecha actual, de lo contrario, el bot pedirá ingresar otra fecha para la tarea.
5. La tarea se ha creado exitosamente y ha sido guardada en la lista de tareas, donde estas se organizan desde la de la fecha más cercana hasta la de la fecha más lejana.

# Ver lista de tareas agendadas
Es posible ver la lista de tareas pendientes del bot ingresando el comando `/Visualizar`. Esto hará que el bot retorne una lista vertical ordenada desde la tarea con la fecha más próxima hasta la tarea con la fecha más lejana, donde cada tarea tiene el formato:  
> *Dia: DD/MM/AAAA*  
*>Nombre de la Tarea< (hh:mm)*  
*Descripción de la tarea*

# Recordatorio de tarea
Cada tarea agregada al bot tiene una fecha asociada, y una vez que se alcance dicha fecha, el bot automáticamente entregará al usuario la tarea a modo de recordatorio y la eliminará de la lista de tareas pendientes. El resultado será algo de la siguiente forma:
> *Tarea ha finalizado:*        
*Dia: DD/MM/AAAA*  
*>Nombre de la Tarea< (hh:mm)*  
*Descripción de la tarea*

# Modificar tarea
Es posible modificar los datos de cualquiera de las tareas guardadas en la lista del bot ingresando el comando `/Editar`. La secuencia es la siguiente:
1. Se ingresa el comando `/Editar` en el chat del bot.
2. Se ingresa el nombre de la tarea cuyos datos se quieren modificar. Si no se encuentra la tarea indicada, el bot retorna un mensaje pidiendo intentar de nuevo; el bot distingue mayúsculas de minúsculas en los nombres de las tareas, por lo que es necesario ingresar el nombre exacto de la tarea que se quiere modificar.
3. El bot pregunta si se quiere cambiar el nombre de la tarea seleccionada. Si se quiere cambiar el nombre, se ingresa el nuevo nombre en el chat del bot, de lo contrario, se ingresa `no`.
4. El bot pregunta si se quiere cambiar la descripción de la tarea seleccionada. Si se quiere cambiar la descripción, se ingresa la nueva descripción en el chat del bot, de lo contrario, se ingresa `no`.
5. El bot pregunta si se quiere cambiar la fecha de la tarea seleccionada. Si se quiere cambiar la fecha, se ingresa la nueva fecha en el chat del bot, de lo contrario, se ingresa `no`.
6. Los cambios son aplicados a la tarea seleccionada, de modo que esta ha sido modificada exitosamente.

# Eliminar tarea
Es posible eliminar una tarea de la lista de tareas del bot ingresando el comando `/Eliminar`. La secuencia es la siguiente:
1. Se ingresa el comando `/Eliminar` en el chat del bot.
2. Se ingresa el nombre de la tarea que se desea eliminar. Si no se encuentra la tarea indicada, el bot retorna un mensaje pidiendo intentar de nuevo; el bot distingue mayúsculas de minúsculas en los nombres de las tareas, por lo que es necesario ingresar el nombre exacto de la tarea que se desea eliminar.
3. La tarea indicada ha sido eliminada exitosamente de la lista de tareas del bot, y esta ha sido reordenada.
