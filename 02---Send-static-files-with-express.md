

#  Send static files with Express 

Riprendi il [progetto precedente](https://docs.google.com/document/d/1vHVfaifEwroLRDEtufKLbFYEnJvi0xSN3iaBFcV_G6I/) e crea un nuovo progetto Node all’interno di una cartella chiamata EXPRESS_STATIC_FILES, installa express e avvia il progetto come nell’esercizio precedente.

Modifica la chiamata alla funzione get di Express come segue


```
//assuming app is express Object.
app.get('/', function(req,res) {
 res.sendFile('index.html');
});
```


E crea un file index.html all’interno del tuo progetto (Scrivi “Ciao Mondo” all’interno del file)



![file_structure](https://user-images.githubusercontent.com/45386801/123924160-f6d78b00-d989-11eb-95a7-567f2f232eb3.jpg)


Riavvia il progetto (node app.js) e riceverai un errore come output. Questo perché sendFile vuole il percorso assoluto in cui si trova il file index.html

Passiamo quindi alla funzione sendFile il percorso in cui si trova la cartella del progetto + il nome del file che vogliamo restituire come homepage


```
const path = require('path');

app.get('/',function(req,res){
 res.sendFile(path.join(__dirname, 'index.html')); //__dirname : Ritorna la cartella del progetto
});
```


Riavvia il progetto e dovresti ottenere la scritta Ciao Mondo

Supponiamo ora di voler creare un sito web con la seguente struttura:


```
---+ index.html
---+ about.html
---+ sitemap.html
--- app.js
----package.json
```


Crea dunque le tre pagine index, about e sitemap (Scrivi quello che vuoi nelle pagine)

E modifica il file app.js aggiungendo i due metodi get necessari a raggiungere le due nuove pagine come  nell’esempio sotto.


```
app.get('/about',function(req,res){
 res.sendFile(path.join(__dirname,'about.html')); //__dirname : Ritorna la cartella del progetto
});
```


Verifica di poter navigare su tutte e tre le pagine inserendo il percorso nell’URL



![Get-Post](https://user-images.githubusercontent.com/45386801/123924243-1078d280-d98a-11eb-95c1-4f54bacc899c.gif)



### DOMANDE A CUI RISPONDERE



1. A cosa serve il metodo sendFile(nomefile) del parametro res della funzione get?
2. E’ possibile passare ad Express un percorso relativo di un file statico?
3. A cosa serve il metodo join del modulo path? (es: `path.join(__dirname,'about.html'))`
4. A cosa serve specificare un valore nel primo parametro del metodo app.get della libreria express? 
5. Cosa riceve come parametri il metodo app.get(p1, p2);
    1. In particolare cos’è p2?