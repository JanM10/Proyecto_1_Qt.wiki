## JSON
El json es un array compuesto por sub-arrays o sublistas, las cuales se utilizaron 4 durante el desarrollo de C! (Dirección de memoria, Bytes del tipo de dato, nombre de la Variable y valor de la variable). Cada uno cumple una función específica dentro del proyecto, todas pertenecientes a la parte de RAM Live View.
* **Dirección de memoria:** Almacena y muestra la dirección de memoria del dato en cuestión.
* **Bytes del tipo de dato:** Muestra la cantidad de bytes que utiliza el dato.
* **Nombre de la variable:** Almacena el nombre que se le asignó al dato por el usuario.
* **Valor de la variable:** Almacena el valor del dato (número si se trata de un int, float o double; o una letra o conjunto de letras si se trata de un string).

        mserver::mserver(QWidget *parent): QMainWindow(parent), ui(new Ui::mserver)
         {
        ui->setupUi(this);
        mSocket = new QLocalSocket(this);

         connect(mSocket, &QLocalSocket::readyRead, [&](){
         QTextStream T(mSocket);
         ui->listWidget->clear();

        string entradaJSON = T.readAll().toStdString();
        json newJson = json::parse(entradaJSON);
        for(int i = 0; i<newJson["Nombre de la variable"].size(); i++){
            arregloIntLong[i].nombreVariable = newJson["Nombre de la variable"][i];
            arregloIntLong[i].valorVariable = newJson["Valor de la variable"][i];
            arregloIntLong[i].valorBytes = newJson["Bytes del tipo de dato"][i];

            cout << arregloIntLong[i].get_nombreVariable() << endl;
            cout << arregloIntLong[i].get_valorVariable() << endl;
            cout << arregloIntLong[i].get_valorBytes() << endl;
            cout << arregloIntLong[i].get_direccionMem() << endl;
        }
        ui->listWidget->addItem();
        cout << entradaJSON << endl;
           });
           mSocket->connectToServer("MiServidorLocal");
        }