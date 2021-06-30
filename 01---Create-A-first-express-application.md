

#  Create A first express application

All’interno dell’architettura di un’applicazione web, uno dei componenti principali è costituito dal server.

In questa semplice applicazione costruiremo un piccolo server usando Node ed Express. 

![express](https://user-images.githubusercontent.com/45386801/123922972-d8bd5b00-d988-11eb-9984-a030b1ab3892.jpg)


Per prima cosa è necessario installare Express


# **Installazione di express**

Presumendo che sia stato già installato [Node.js](https://nodejs.org/), creare una directory in cui conservare l’applicazione e renderla la directory di lavoro.


```
$ mkdir ESEMPIO_EXPRESS
$ cd ESEMPIO_EXPRESS
```


Utilizzare il comando npm init per creare un file package.json per l’applicazione. Per ulteriori informazioni sul funzionamento di package.json, consultare [Informazioni specifiche sulla gestione di package.json di npm](https://docs.npmjs.com/files/package.json).


```
$ npm init
```


Questo comando richiede di specificare alcune informazioni, ad esempio il nome e la versione dell’applicazione. Per il momento, è possibile semplicemente premere il tasto INVIO per accettare i valori di default per molti di esse, ad eccezione di quanto segue:


```
entry point: (index.js) app.js
```


Immettere app.js o qualsiasi altra cosa come nome del file principale. Se si desidera che sia index.js, premere il tasto INVIO per accettare il nome file predefinito consigliato.

Il comando npm init ha generato un file package.json che contiene alcune informazioni (meta-dati) sulla nostra applicazione


```Javascript
{
 "name": "esempio_express",
 "version": "1.0.0",
 "description": "Bella applicazione",
 "main": "app.js",
 "scripts": {
   "test": "echo \"Error: no test specified\" && exit 1"
 },
 "author": "",
 "license": "ISC",
 "dependencies": {
   "express": "^4.17.1"
 }
}
```


Oltre a indicare il nome, la versione, l’autore ecc…  \
Il file package.json contiene una voce “dependencies”. Dopo aver installato express il nostro progetto avrà una prima dipendenza (express appunto).  Sono queste dipendenze che permettono al comando npm install di installare tutti i moduli che servono all’applicazione.

![npm](https://user-images.githubusercontent.com/45386801/123923084-f38fcf80-d988-11eb-94ff-2dfcf1a4355d.jpg)

Quindi installare Express nella directory `ESEMPIO_EXPRESS` e salvarlo nell’elenco delle dipendenze. Ad esempio:

```
$ npm install express --save
```

### Creare l’applicazione

Nella directory `ESEMPIO_EXPRESS`, creare un file denominato app.js (o in qualsiasi modo abbiate chiamato l’entry point) e aggiungere il seguente codice:

```Javascript
var express = require('express');
var app = express(); 
app.get('/', function (req, res) {
  res.send('Hello World!');
});
app.listen(3000, function () {
  console.log('Example app listening on port 3000!');
});
```

L’applicazione avvia un server e resta in ascolto sulla porta 3000 per le connessioni. L’applicazione risponde con “Hello World!” per le richieste all’URL root (/) o **_route_**. Per qualsiasi altro percorso, risponderà con il messaggio **404 Non trovato**.

Eseguire l’applicazione con il seguente comando:


```
$ node app.js
```

Successivamente, caricare [http://localhost:3000/](http://localhost:3000/) su un browser per visualizzare l’output.

### DOMANDE A CUI RISPONDERE

1. A cosa serve il comando npm init?
2. Cos’è l’entry point dell’applicazione?
3. Cos’è il file package.json?
4. A cosa serve la voce dependencies del file package.json?
5. A cosa serve il comando require in Node?
6. A cosa serve il metodo get della libreria express?
7. A cosa serve il metodo listen della libreria express?
8. Quanti e quali parametri necessita la funzione get della libreria express?
9. A cosa serve il parametro res della funzione passata come parametro al metodo get?
10. A cosa serve il metodo send del parametro res?
