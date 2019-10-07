In questa sezione sono riportate delle correzioni sulle varie parti del libro o precisazioni ove si rendessero necessarie.

Ringrazio tutti i lettori che hanno segnalato gli errori, o che mi hanno inviato i loro suggerimenti e critiche, via mail o sulla pagina facebook dedicata al libro https://www.facebook.com/programmare.con.csharp.


## Capitolo 4
### pagina 196, paragrafo Operatori di Shift
L'esempio di shift con << utilizza il tipo byte
----
byte i = 1;
byte shift = i << 3;
----
ma provando a compilare restituisce un errore in quanto il risultato dell'operazione è un int.
L'esempio corretto, riportato più avanti nel paragrafo, è con il tipo int al posto di byte:
----
int i = 1;
int shift = i<<3;
----

## Capitolo 8
### pagina 382, domanda 6
La domanda inizia con _Se obj è null_, ma quella corretta è _Se name è null_

## Capitolo 9
### pagina 390, paragrafo Classi Generiche

L'esempio di classe Lista<T> utilizza il nome di campo elements, ma nel costruttore viene inizializzato il campo array. La classe corretta è quindi:

----
public class Lista<T>
{
   private T[] array;
   public Lista(int len)
   {
      array=new T[len];
   }
}
----

## Capitolo 11
### pagina 497, domanda 5
La domanda si riferisce al metodo _myButton_Click_, ma il nome corretto è _button1_Click_

### pagina 538, domanda 8
Il codice della domanda è errato e va scritto invece nel seguente modo;

----
var query=from giorno in giorni
where giorno.Length == giorni.Max(g=>g.Length)
select giorno;
----


## Capitolo 12
### pagina 567, paragrafo Esecuzione di metodi asincroni

Il risultato dell'esempio di esecuzione del Main, riportato nella pagina, è errato. Il risultato corretto è il seguente:

----
before
before await
after
start task
end task
after await
----


## Appendice A
### pagina 567, paragrafo Costruzione di stringhe

Nell'esempio seguente, l'istruzione non ha i doppi apici finali e non è chiusa dal punto e virgola:

---- 
string str=@"""Questa stringa è fra doppi apici" // "Questa stringa è fra doppi apici"
---- 

L'esempio corretto è

---- 
string str=@"""Questa stringa è fra doppi apici"""; // "Questa stringa è fra doppi apici"
---- 
