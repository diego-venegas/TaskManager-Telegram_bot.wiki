# Acerca de este repositorio
El presente repositorio contiene el código fuente de un bot de Telegram destinado al manejo de tareas pendientes, las cuales consisten de un titulo, una descripción y una fecha limite.

# ¿Cómo empezar?
1. Descargar e instalar Telegram para móvil y desktop desde su playstore de preferencia (GooglePlayStore, AppleStore, etc) o desde `https://telegram.org/` y crearse una cuenta.
2. Descargar e instalar Python 3 desde `https://www.python.org/downloads/`, de preferencia desde la versión 3.6 en adelante.
3. Instalar la libreria python-telegram-bot ingresando el siguiente comando en la terminal de su sistema operativo:\
`pip3 install python-telegram-bot`
4. Ir a la carpeta principal del proyecto usando la terminal de su sistema operativo y ejecutar el archivo `botController.py` ingresando el siguiente comando:  
`py botController.py`   
Este archivo deberá ser ejecutado cada vez que se desee usar el bot y debe mantenerse ejecutando mientras este se esté usando.
5. Ingresar al link `t.me/tsk_mngr_bot`, abrir el bot en Telegram e introducir el comando `/start` en el chat para poner a funcionar el bot. Este comando deberá ser ingresado cada vez que se ponga en funcionamiento el bot.
6. A partir de ahora podrá acceder a las distintas opciones del bot con el comando '/Opciones' y posteriormente podrá ingresar tareas a éste presionando el botón `Crear`, ver las tareas agendadas presionando `Visualizar`, eliminar tareas presionando `Eliminar` y modificar tareas presionando `Editar`. Para información más detallada acerca de las interacciones con el bot, vea nuestra [guía de funcionalidades](https://github.com/diego-venegas/TaskManager-Telegram_bot/wiki/Gu%C3%ADa-de-funcionalidades).