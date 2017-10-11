
In questa sezione sono riportate delle correzioni sulle varie parti del libro o precisazioni ove si rendessero necessarie.

Ringrazio tutti i lettori che hanno segnalato gli errori, o che mi hanno inviato i loro suggerimenti e critiche, via mail o sulla pagina facebook dedicata al libro https://www.facebook.com/programmare.con.csharp.


## Capitolo 4
### pagina 196, paragrafo Operatori di Shift
L'esempio di shift con << utilizza il tipo byte

`byte i = 1; //0000 0001`

`byte shift = i<<3; //0000 1000`

ma provando a compilare restituisce un errore in quanto il risultato dell'operazione è un int.
L'esempio corretto, riportato più avanti nel paragrafo, è con il tipo int al posto di byte:

`int i = 1;`

`int shift = i<<3; //=8`

