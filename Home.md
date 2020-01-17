## Esercizio HiHello
Ho iniziato creando la classe "Hi" e la classe "Hello", dopo di ché ho  inserito in ognuna i rispettivi costruttori. Successivamente ho inserito i metodi "run" con all'interno un ciclo "for" per far stampare dieci volte nel main il testo.
Poi ho creato gli oggetti nel main e li ho fatti partire con la funzione "start" e cosi ho stampato dieci volte sia il messaggio di hi, che quello di hello. 

## Esercizio SayHiHello
In questo secondo esercizio ho seguito lo stesso procedimento dell'esercizio precedente, con la sola differenza di aver stampato tre parole diverse anziché due.

## Esercizio Inc1000
Ho iniziato creando una classe Inc1000 con all'interno una variabile "count" e il ciclo for per ripetere l'operazione di incremento poi ho aggiunto l'opzione di "Thread.sleep" per stoppare l'incremento. 
Dopodiché ho fatto partire nel main i due threads accedendo alla variabile di classe "count" tramite il comando  "Inc1000.count", e facendo arrivare il contatore a 2000, ma avendo una variabile condivisa sono avvenuti dei conflitti.
I conflitti sono avvenuti perché anche il main è un thread di per sé, e quindi stamperà anch'esso prima della fine dell'esecuzione dei due threads avviati.
Per risolvere questo problema quindi ho aggiunto alla classe "Inc1000", il metodo "Inc1" con la parola chiave "Synchronized" che ha anche la particolarità di essere "static", dunque capace di trasformare il metodo "Inc1" di classe al fine di farlo utilizzare ai due threads e di aspettare l'altra variabile che metta il nuovo valore incrementato in memoria, così facendo ho risolto il conflitto.