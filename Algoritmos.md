## Servidor-Cliente
El Servidor se encarga del manejo del IDE, por lo que este debe manejar las entradas y salidas de este, pero también poder manejar las entradas y salidas por medio de los sockets hacia el Cliente.

    MainWindow::MainWindow(QWidget *parent): QMainWindow(parent), ui(new Ui::MainWindow)
    {
    ui->setupUi(this);
    mLocalServer = new LocalServer(this);

    if(!mLocalServer->listen("MiServidorLocal")){
        QMessageBox::critical(this, "Error", mLocalServer->errorString());
    }
    else{
        QMessageBox::information(this, "Servidor","Iniciando...");
        cout << "Servidor Iniciado" << endl;
       }
    }

## Regex
Regex es una librería compuesta por algoritmos de búsqueda. Regex ayuda a buscar palabras o letras especificas, pueden ser pablaras mas letras, palabras mayúsculas o minúsculas, con o sin espacios, palabras especificas etc. Este ayudó para identificar si se estaba declarando una variable o no, también para separar un string en sub-strings que fueran de utilidad a la hora de mandarlos al JSON.


    void MainWindow::separarTexto( ){
    string textoCortado = "";
    smatch results;
    regex soloLetras("[a-zA-Z]+");
    regex igualDespues("^\\w+( +\\w+)*$");
    sregex_iterator lastmatch;

    listaJSON["Direccion de Memoria"] = {};
    listaJSON["Bytes del tipo de dato"] = {};
    listaJSON["Nombre de la variable"] = {};
    listaJSON["Valor de la variable"] = {};

    //lines[i].contains("struct")
    //lines[i].contains("reference<tipo>")

    for(int i=0; i<lines.size()-1; i++){
        textoCortado = lines[i].toStdString();

        if(lines[i].contains("int") || lines[i].contains("long") || lines[i].contains("float") || lines[i].contains("double")){
            printIntFloatMatches(textoCortado);
        }

