# Finestra Modifica Stazioni

Questa finestra permette di modificare i dettagli della stazione.
Può essere aperta dal **Manager Stazioni**, vedi [Edit Station](https://github.com/gfgit/ModelRailroadTimetablePlanner/wiki/Stations-Manager_it#edit-station).

Ha 5 sezioni:
* [Stazione](#station-tab)
* [Gate](#gates-tab)
* [Binari](#tracks-tab)
* [Connessioni Binari](#track-connections-tab)
* [Connessioni Gate](#gate-connections-tab)

![Screenshot della Finestra Modifica Stazioni](images/edit-station_it.png "Screenshot della Finestra Modifica Stazioni")
> In questa immagine si vede la stazione di Adria mentre viene modificata

***

## Scheda Stazione {#station-tab}

In questa scheda puoi impostare i dettagli base della stazione:

| Attributo  | Descrizione                                                                                                                                                                                                                                                      |
|------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Nome       | Nome completo della stazione.<br>Utilizzato nell'Editor Servizi e nei Fogli Esportati di stazioni, turni e servizi.                                                                                                                                              |
| Nome Abbr. | Abbreviazione del nome della stazione.<br>Questo nome è usato nel Grafico Linea Ferroviaria e nel Grafico Turni.<br>NOTA: deve essere diverso dal nome completo, lasciare vuoto per usare sempre il nome completo.                                               |
| Tipo       | Il tipo di stazione può essere: Normale, Fermata Semplice<br>Bivio: i treni possono solo transitare.<br>Fermata Semplice: i treni possono anche fermarsi.<br>Stazione Normale: può essere anche l'Origine o Destinazione dei treni. |
| Telefono   | Numero di telefono della stazione.<br>Lasciare vuoto se la stazione non un telefono associato.                                                                                                                                                                   |

> NOTE: il nome e il nome abbreviato (se impostato) delle stazioni devono essere UNICI. Non sono ammessi duplicati.

### Piano Stazione SVG
Puoi **`Aggiungere`** una SVG come Piano Stazione.
Puoi salvare, **`Salva`**, la SVG su file.
Per cambiare SVG clicca prima su **`Rimuovi Immagine`** per rimuovere l'immagine precedentemente impostata.
Infine puoi esportare la struttura della stazione in formato XML con **`Salva XML in file`**

## Scheda Gate {#gates-tab}

I Gate rappresentano le entrate (e uscite) della stazione, sono i punti di inizio e termine delle tratte Ferroviarie (segmenti).
Sono nominati con una singola lettera maiuscola (A-Z) (Senza accenti).
Per semplicità ogni stazione viene considerata con 2 lati: Ovest (sinistra) ed Est (destra).
Ogni gate deve essere sul lato Ovest o Est.
Va impostato il numero di binari che escono da questo Gate (**`Binari in Uscita`**),
di solito è uguale al numero di binari del segmento collegato.

## Scheda Binari {#tracks-tab}

Aggiungi, rimuovi, modifica o riordina i binari della stazione.

| Attributo:            | Descrizione                                                                                                                                                                                                                                   |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Nome                  | Track name. Can contain letters, numbers and spaces.<br>Choose short names.<br>Nome del binario. Può contenere lettere, numeri e spazi.<br>Scegliere nomi corti.                                                                              |
| Colore                | Colore personalizzato nel Grafico Linea Ferroviaria.<br>Impostare bianco per usare il colore di default.                                                                                                                                      |
| Elettrificato         | Mettere spunta se è possibile la trazione elettrica su questo binario.<br>Nel Grafico Linea Ferroviaria, il nome del binario diventa blu.                                                                                                     |
| Corretto<br>Tracciato | Mettere spunta se questo binario collega in modo diretto 2 gate su lati opposti.<br>Di solito questi binari possono avere deviatoi ma seguono un percorso dritto.<br>Nel Grafico Linea Ferroviaria, il nome del binario diventa **Grassetto** |
| Lunghezza             | Lunghezza totale del binario della stazione modello in centimetri.<br>I treni che fermano su questo binario non dovrebbero eccedere questa lunghezza.                                                                                         |
| Passeggeri            | Mettere spunta se questo binario ha traffico passeggeri.<br>Puoi impostare una lunghezza inferiore per i treni passeggeri.                                                                                                                    |
| Merci                 | Mettere spunta se questo binario ha traffico merci.<br>Puoi impostare una lunghezza inferiore per i treni merci.                                                                                                                              |
| Max Assi              | Massimo numero di assi per i treni che fermano.<br>Attualmente questo dato non è utilizzato. Preferire la lunghezza in centimetri.                                                                                                            |

## Scheda Connessioni Binari {#track-connections-tab}

| Valore       | Descrizione                                                          |
|--------------|----------------------------------------------------------------------|
| Binario      | Binario di stazione da connettere.                                   |
| Lato         | Lato del binario da connettere, di solito è lo stesso lato del Gate. |
| Gate         | Gate a cui connettere questo binario.                                |
| Binario Gate | Binario del Gate a cui connettere questo binario della stazione.     |

## Scheda Connessioni Gate {#gate-connections-tab}

Questa scheda permette di creare nuove tratte ferroviarie che iniziano da uno dei Gate della stazione corrente.
Le tratte devono terminare in un Gate di una stazione differente.
I Gate possono essere connessi ad una sola tratta.
Puoi impostare la lunghezza della tratta in chilometri, il suo nome etc.
