## Servidor-Cliente
El Servidor se encarga del manejo del IDE, por lo que este debe manejar las entradas y salidas de este, pero también poder manejar las entradas y salidas por medio de los sockets hacia el Cliente.

## Regex
Regex es una librería compuesta por algoritmos de búsqueda. Regex ayuda a buscar palabras o letras especificas, pueden ser pablaras mas letras, palabras mayúsculas o minúsculas, con o sin espacios, palabras especificas etc. Este ayudó para identificar si se estaba declarando una variable o no, también para separar un string en sub-strings que fueran de utilidad a la hora de mandarlos al JSON.

`void MainWindow::separarTexto( ){
    string textoCortado = "";
    smatch results;
    regex soloLetras("[a-zA-Z]+");
    regex prueba("^([a-zA-Z]+)(?=.)([+-]?([0-9]*)(\\.([0-9]+))?)$");
    regex igualDespues("^\\w+( +\\w+)*$");
    sregex_iterator lastmatch;
`