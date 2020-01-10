## Esercizio HiHelloSay
Ho iniziato creando la classe Hi e la classe Hello, dopo di ché ho  inserito in ognuna i rispettivi costruttori. Successivamente ho inserito i metodi "run" con all'interno un ciclo "for" per ripetere far stampare 10 volte nel main il testo.
Poi ho creato gli oggetti nel main e li ho fatti partire con la funzione "start" e cosi ho stampato 10 volte sia il messaggio di hi, che quello di hello. Infine ho utilizzato lo stesso procedimento per la classe Say, avviando così tre thread contemporaneamente. 

## Esercizio Inc1000
Ho iniziato creando una classe Inc1000 con all'interno una variabile "count" e il ciclo for per ripetere l'operazione di incremento poi ho aggiunto l'opzione di "Thread.sleep" per stoppare l'incremento. 
Dopodiché ho fatto partire nel main i due threads facendo arrivare il contatore a 2000, ma avendo una variabile condivisa sono avvenuti dei conflitti.
Per risolvere questo problema quindi ho aggiunto alla classe "Inc1000", il metodo "Inc1" con la parola chiave Synchronized che ha la particolarità di aspettare l'altra variabile che metta il nuovo valore incrementato in memoria, così facendo ho risolto il conflitto.