## Descripción del código
![image](https://github.com/user-attachments/assets/c9532b9c-15a2-494e-be7b-1350cf3772bc)
* En la primera línea se importa Sys que es una libreria que nos permite manejar argumentos del sistema y cerrar correctamente la app.
* De PyQt5 se importa las clases necesarias para crear ventanas (QMainWindow, QApplication).
* interfaz es el archivo .py generado desde Qt Designer (usando pyuic5), en cual contiene la clase Ui_MainWindow la cual contiene todos los widgets.

![image](https://github.com/user-attachments/assets/74929b61-aff8-4d4f-9996-b5f43892751b)
* Se crea una clase Ventana que hereda de QMainWindow.
* Ui_MainWindow() carga la interfaz gráfica creada con Qt Designer.
* setupUi(self) conecta los widgets (botones, campos de texto, etc.) a la ventana.

![image](https://github.com/user-attachments/assets/d3b44b7b-8e96-488d-870a-13f426a75ee5)
* Conecta el botón llamado "Boton" con la función analizar_texto, que se ejecutará cuando el usuario haga clic.

![image](https://github.com/user-attachments/assets/6d20d327-63c2-4d3b-9724-2ad323bb887b)

Esta función se activa cuando el boton es oprimido.
* Las primeras tres líneas obtienen los datos desde la interfaz.
* Nombre_Arch: el nombre que el usuario quiere darle al archivo.
* Texto_Escribir: el texto que se quiere escribir.
* Num_Lin_Arch: cuántas veces se repetirá el texto.

![image](https://github.com/user-attachments/assets/c8c66d55-7e43-414c-bc42-ad4bf07c181a)
* Esta línea crea o sobrescribe un archivo de texto con el nombre que el usuario escribió en la interfaz.
> * "w" significa modo escritura.
* Después en las soguientes línes se escribe el texto tantas veces como lo indicó el usuario.

![image](https://github.com/user-attachments/assets/b403d945-964c-450e-b5a8-081bae4d7580)
* Lee todo el contenido del archivo en una sola cadena de texto.

![image](https://github.com/user-attachments/assets/f286a8d6-f497-4c30-b815-ae3b41aefe9d)
* En estas líneas se cuentan las vocales y consonantes.
* Primero convierte todo el texto en minusculas "contenido.lower()".
* Para obtener cuantas vocales y consonantes son hace lo siguiente:
> Cuenta cuántos caracteres son:
> * Vocales: si están en 'aeiouáéíóú'
> * Consonantes: si son letras (isalpha()) y no son vocales.
> >  isalpha() comprueba si es un caracter del alfabeto.

![image](https://github.com/user-attachments/assets/94039e34-49f7-41d1-8621-60c1d26a3e3c)
* Escribe los números de vocales y consonantes en los campos de la interfaz.

![image](https://github.com/user-attachments/assets/0b0af755-89c3-417e-8f67-1acfb08d7458)
* Y por ultimo esta la función la cual crea la aplicación de Qt.
* Muestra la ventana principal.
* exec_() mantiene la ventana abierta hasta que el usuario la cierre.

Para generar el código para la configuración de la interfaz gráfica (setupUi) se escribe el siguiente comando en la terminal:

`pyuic5.exe -x interfaz.ui -o interfaz.py`

El archivo .ui es el archivo que se creó desde Qt Designer mientras que el .py es el que se va a crear. 

En esta función abajo del setupUi, se puede observar todos los elementos que hemos puesto en la interfaz utilizando Qt Designer junto con su nombre y el tipo de elemento que es. 

![image](https://github.com/user-attachments/assets/9522d582-d02b-464b-9af0-76cfaaf60fe4)









