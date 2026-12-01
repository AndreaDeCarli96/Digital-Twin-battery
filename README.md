
La curva `OCV(SOC)` è definita per punti (da 3.00 V a SOC = 0 fino a 4.15 V a SOC = 1, tipica di una cella agli ioni di litio) e interpolata linearmente con `np.interp`.

---

## Cosa fa il notebook

1. **Giorno 1 – Calibrazione.** Genera un profilo di corrente a gradini (3 ore, blocchi da 5 minuti con valori casuali tra 0, 5, 10, 20 A e −8 A in ricarica) e simula le misure della batteria nuova con rumore gaussiano di 3 mV. Il twin parte da una stima iniziale sbagliata dei parametri e li ricava con `scipy.optimize.least_squares`, con limiti fisici sui valori.

2. **Validazione.** Il twin calibrato viene provato su un nuovo profilo di carico mai visto e si calcola l'errore **RMSE**.

3. **Un mese dopo – Monitoraggio.** La batteria è invecchiata (capacità più bassa, resistenze più alte). Il twin, non aggiornato, confronta la sua previsione con la misura: se l'RMSE supera la soglia di **20 mV** scatta l'allarme.

4. **Ricalibrazione.** Il twin si aggiorna sui nuovi dati, partendo dai parametri precedenti. L'aumento di `R0` stimata è un indicatore dell'invecchiamento.

Dopo la ricalibrazione l'errore torna al livello del rumore di misura. La `R0` stimata passa a **0.0165 Ω (+38% rispetto al giorno 1)**, segnale di batteria invecchiata.

Il grafico finale (`risultati_digital_twin.png`) mostra tensione misurata e prevista, e l'errore in mV, con e senza ricalibrazione.

---

## Requisiti

- Python 3.11 (testato)
- numpy
- scipy
- matplotlib
- jupyter

---

## Limiti e possibili sviluppi

- I dati sono sintetici e generati con lo stesso modello usato per la stima, quindi la calibrazione è favorita. Un passo successivo è provare il twin su misure reali.
- La curva OCV è assunta nota e fissa; il SOC iniziale è fissato a 0.9.
- Non sono modellati temperatura, isteresi e dipendenza dei parametri dal SOC.
- La ricalibrazione è fatta in blocco sui dati di una sessione; si potrebbe passare a una stima ricorsiva (ad esempio un filtro di Kalman) per seguire l'invecchiamento in tempo reale.
