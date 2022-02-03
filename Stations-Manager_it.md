# Manager Stazioni

Il layout ferroviario può essere modificato nel **Manager Stazioni** (`Modifica -> Stazioni`)

Ha 3 sezioni:
* [Stazioni](#stations-tab)
* [Tratte](#segments-tab)
* [Linee](#lines-tab)

![Screenshot del Manager Stazioni](images/stations-manager_it.png "Screenshot del Manager Stazioni")
> In questa immagine si può vedere che la terza stazione è selezionata (Di nome 'Cavanella...')

***

## Scheda Stazioni {#stations-tab}

Questa scheda permette di aggiungere, rimuovere o modificare le stazioni.
Le stazioni rappresentano i nodi del layout.

### Aggiungi Stazione

Scegli un nome per la nuova stazione. Il nome non può essere vuoto o già presente nel layout.
La nuova stazione inizialmente è vuota, devi [modificarla](#edit-station).

### Rimuovi Stazione

Prima seleziona una stazione nella tabella (puoi usare i filtri per trovare rapidamente la stazione che stai cercando).
Poi clicca `Rimuovi`.
> NOTA: se una stazione è connessa ad altre stazioni con delle tratte non può essere rimossa.
> Devi prima rimuovere i segmenti connessi alla stazione.

### Modifica Stazione {#edit-station}

Basic details can be directly edited by clicking on desired cell on table.

For advanced edit, first select one station on the table (you can use filter to quickly find the station you are looking for).
Then click `Edit`. (See [Edit Station Dialog](https://github.com/gfgit/ModelRailroadTimetablePlanner/wiki/Edit-Stations))

## Scheda Tratte {#segments-tab}

Questa scheda permette di aggiungere, rimuovere o modificare le tratte ferroviarie (segmenti).
I segmenti rappresentano le connessioni tra 2 stazioni.

## Scheda Linee {#lines-tab}

Questa scheda permette di aggiungere, rimuovere o modificare le linee ferroviarie.
Le Linee sono una raggruppamento di segmenti adiacenti.
Per esempio in un layout del tipo `A <-> B <-> C`:
* `A`,`B` e `C` sono stazioni
* `<->` rappresentano i segmenti che connettono 2 stazioni adiacenti (es. `A <-> B`)
* La linea è il raggruppamento dei 2 segmenti quindi mostrerà `A <-> B <-> C`
