# Proyecto C!
## Descripción del problema

Se requiere implementar el editor del pseudolenguaje C!, que tiene una sintaxis derivada del lenguaje C. Se crea un editor de texto de este lenguaje en C++, usando una interfaz con la librería de Qt. En este editor de texto se podrán agregar variables de diferente naturaleza, como enteros, strings, doubles, etc. Al correr el programa, se revisará si las líneas de código implementadas están siendo usadas correctamente y, además de mostrar funciones de print si así se requieren, también se ve en tiempo real, el estado del RAM conforme cada línea de C!. La ejecución se hace de manera detenida, al estilo de depuración, de manera que se pueda leer cada línea de código correctamente. En caso de que el IDE detecte un error de sintaxis o semántico, la ejecución del programa se detiene y se muestra el error en STdout. El usuario podrá detener la ejecución o avanzar línea por línea.

## Funcionamiento del programa
Al iniciar el programa, se abre el IDE de C!, donde se puede escribir como cualquier IDE, con sus variables y datos específicos. Al tener un código que pueda compilar, el programa revisa cada línea por si existe algún error de sintaxis, en cuyo caso mostrará en la pantalla de STdout. Si no existe ningún error, el programa se compila y hace las funciones establecidas por el usuario.
### RAM Live View
Esta parte del programa se encuentra a la derecha de la caja de texto usada para ingresar los datos que se requieran para el programa en el IDE de C!. En este muestra cuánta RAM se está consumiendo por el programa y cuáles son las direcciones de memoria de cada línea que C! ejecute correctamente. Muestra en tiempo real, ya que se le está llamando constantemente para que muestre los datos, sus direcciones, cuántos de estos datos hay en el programa, etc.

### Variables y datos
En C! existen diferentes datos editables, derivados del lenguaje C, que tienen espacio específico dentro de la RAM utilizable, los cuales incluyen los siguientes:
* **int:** Ocupa 4 bytes en la memoria.
* **long:** Ocupa 8 bytes en la memoria.
* **char:** Ocupa 1 byte en la memoria.
* **float:** Ocupa 4 bytes en la memoria.
* **double:** Ocupa 8 bytes en la memoria.


### Diagrama de Clases
![](https://github.com/JanM10/Proyecto_1_Qt/blob/main/Diagrama%20de%20clases%20-%20Proyecto%20C!.png)