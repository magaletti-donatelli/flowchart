#Laboratorio Flowchart

##Introduzione e scopo
Laboratorio Flowchart è un progetto didattico per permettere la creazione e il testing di diagrammi di flusso, 
direttamente tramite browser.
E' fortemente ispirato all'applicazione Flowgorithm e ne garantisce una certa compatibilità, nelle sue funzionalità basilari 
(vedere sezione Compatibilità). Lo scopo principale di Laboratorio Flowchart è quello di permettere di sviluppare flowchart 
anche a studenti che usano computer con sistema operativo diverso da Windows, potendo eseguire l'applicazione senza necessità 
di istallazione di alcun software sul proprio computer o tablet, sfruttando il browser web. 

Il progetto è implementato col supporto di Codex, ma fortemente guidato per garantire
una user-experience pratica e semplice per studenti alle prime armi con il coding.

##Utilizzo
Cliccare sui pulsanti + per inserire istruzioni, quindi selezionare un blocco per modificarlo. 
Le proprietà sono nel pannello sinistro. Esegui avvia il programma; Passo lo avanza una istruzione alla volta. 
Pausa consente poi di continuare o avanzare singolarmente. Arresta libera l'editor. 
La console richiede gli input e mostra gli output; le variabili sono visibili nel pannello destro.

Il pulsante con la lente nel menu in basso, dopo Adatta, attiva un riquadro Dettaglio in alto a destra: 
passando il mouse sul diagramma si vede la zona ingrandita, circa un blocco, senza cambiare lo zoom principale. 
La vista si aggiorna anche durante l’esecuzione e mantiene l’ultimo dettaglio quando il mouse esce dall’editor. 
Un secondo clic nasconde il riquadro.

Salvare manualmente tramite Salva. Chiudendo la scheda il lavoro non salvato viene perso. 
Nuovo e Apri chiedono conferma in presenza di modifiche. 
La cronologia annulla/ripristina resta solo in memoria.

## Compatibilità
Import/export XML .fprg 2.11: Main senza parametri, variabili scalari Integer/Real/String/Boolean, dichiarazioni, 
assegnazioni, input/output, commenti, If/Else, While, Do e For (crescente e decrescente). 
Nessun supporto per array, funzioni definite dall’utente, breakpoint, grafica o file. 
I file non supportati sono rifiutati prima della sostituzione del progetto. 
Nome, autore e descrizione sono conservati; i metadati di cronologia Flowgorithm non sono riprodotti.

Operatori aritmetici, confronto, logici, concatenazione &, elevamento ^ e sinonimi Unicode/BASIC/C sono supportati. 
Il separatore decimale è il punto. Le variabili sono riconosciute senza distinzione maiuscole/minuscole. 
Le condizioni richiedono Boolean. Gli operatori logici valutano entrambi gli operandi. 
I valori Real assegnati a Integer sono troncati; gli input Integer richiedono un intero. 
Numeri oltre la precisione sicura JavaScript non garantiscono equivalenza con Flowgorithm.

Scelta didattica esplicita: una dichiarazione non inizializza la variabile. La lettura prima di un'assegnazione o input valido genera un errore distinto dall'uso di un nome non dichiarato. Il contatore For è inizializzato dal ciclo. Limiti e passo For sono calcolati all'ingresso.

Dopo 100.000 passi l'esecuzione si ferma in pausa ed è possibile continuare. Limite output: 1000 istruzioni; file importabili fino a 2 MB. L'interprete opera in un Worker senza eval.
