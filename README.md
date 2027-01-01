# Home Map 1.7
Web app installabile su iPhone per annotare planimetrie, dispositivi e gruppi luce. Tutti i dati rimangono in localStorage sul dispositivo; nessun servizio esterno. Caricare solo i file statici di questa app su GitHub Pages, mai i backup o le planimetrie. Non è un software di progettazione elettrica e non fornisce istruzioni di cablaggio. Il tipo dei comandi deve essere confermato sul posto da un elettricista.

- Mappa: importare una foto PNG/JPG/WebP della planimetria (se PDF, esportare una schermata o un'immagine della pagina); oppure creare stanze in uno schema manuale. Un punto viene aggiunto con Aggiungi punto e un tocco sulla mappa. Trascinare a zoom ingrandito; pulsanti +, –, vista completa. È possibile spostare i punti dal dialogo di modifica.
- Punti: filtrare per stanza, tipologia e verifica. Quantità fisica configurabile. 
- Gruppi: associare punti luce e comandi; le linee rappresentano solo associazioni logiche.
- Materiali: conteggio delle quantità per stanza, prezzi e quantità personalizzabili, extra e CSV. Sono incluse anche quantità da verificare.
- Impostazioni: backup/ripristino JSON, serie di riferimento, planimetria. La demo facoltativa contiene solo dati fittizi.
- iPhone: aprire il sito HTTPS in Safari e selezionare Condividi → Aggiungi alla schermata Home. Dopo il primo caricamento online, il Service Worker conserva i file per l'uso offline. I dati del browser possono essere cancellati dal sistema; conservare backup periodici.

- Piani: il selettore in Mappa cambia livello; il pulsante Piani consente di aggiungere e rinominare i livelli, ciascuno con la propria immagine e punti. Un backup 1.0 viene migrato automaticamente a 1.1.

- Placche: seleziona il numero di moduli, configura attuale e progetto, inserisci e riordina dispositivi tramite i controlli; il sistema impedisce di superare la capacità. Elenco Progetto placche separato da Rilevati. I codici AM sono esempi Matix e non certificano la compatibilità.
- Fonti ingombri: https://catalogo.bticino.it/BTI-AM5003-IT, https://catalogo.bticino.it/BTI-AM5012-IT, https://catalogo.bticino.it/BTI-AM5180-IT, https://catalogo.bticino.it/BTI-AM5440_16-IT, https://catalogo.bticino.it/BTI-AM5440_2-IT.

- Versione 1.3: identità visiva tecnica industriale minimal, bianco sporco, nero e arancione pieno; simboli monocromatici distinti per forma e stato verificato/tratteggiato. Formato backup invariato.

- Placche sovrapposte: dal punto selezionare «Altra placca qui». Le scatole fisiche restano distinte, con quota facoltativa Alta/Media/Bassa e/o centimetri, composizione attuale/progetto e foto locale compressa. L’icona sovrapposta apre un elenco per altezza. Le placche non creano collegamenti elettrici automaticamente; associare solo dispositivi confermati.

- Versione 1.4: planimetria fissa, adattata al riquadro; scorrimento pagina normale. Livello punti attivabile/disattivabile e salvato. Impostazioni → Aggiorna solo planimetrie sostituisce le immagini dei piani corrispondenti (stesse proporzioni) senza modificare dati o posizioni.

- Versione 1.6: configuratore a moduli interattivi in pianta ortogonale. I componenti possono occupare posizioni separate; tap sul modulo libero o sul componente per inserire/sostituire/rimuovere. I vecchi backup senza posizione vengono ricostruiti da sinistra a destra, senza riposizionare i punti sulla mappa.

- Versione 1.7: tre stati espliciti del punto e della placca (Da verificare, Da modificare, OK), senza certificare l’impianto; feedback verde dopo salvataggio locale riuscito, rosso in caso di errore. I punti già verificati mantengono lo stato; l’importazione di bozze non li conferma automaticamente.
