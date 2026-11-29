# Bot Cripto Candele

Cruscotto che legge in tempo reale le candele di **BTC, ETH e SOL** (API pubblica di Binance) e fa **trading simulato** con 6 strategie, ognuna con un conto virtuale da 1.000 €.

Tutto il programma sta nel file `index.html`: si apre nel browser, senza installare nulla.

## Strategie
1. **Medie mobili 20/50**: compra all'incrocio rialzista, vende al ribassista
2. **RSI 14**: compra sotto 30, vende sopra 70
3. **MACD 12/26/9**: compra quando il MACD supera la linea segnale, vende al contrario
4. **Bande di Bollinger 20/2**: compra alla banda inferiore, vende alla superiore
5. **Volumi + breakout**: compra se la chiusura rompe il massimo delle 20 candele precedenti con volume sopra la media; vende se la chiusura scende sotto il minimo delle 10 precedenti
6. **Pattern a candela**: compra dopo un pattern rialzista (martello, inglobamento rialzista, stella del mattino), vende dopo uno ribassista (stella cadente, inglobamento ribassista, stella della sera)

Ogni strategia esiste in due versioni con conti separati:
- **solo long**: compra e poi vende, guadagna solo se il prezzo sale
- **L+S (long + short)**: il segnale di vendita apre anche uno short (guadagna se il prezzo scende), il segnale di acquisto lo chiude e ricompra. Senza leva; lo stop loss dello short scatta se il prezzo sale del 3%

Regole comuni: commissione 0,1% per operazione, stop loss 3%, una posizione per moneta per strategia, ordini al prezzo di chiusura della candela.
Riferimento: **compra e tieni** (1.000 € divisi sulle tre monete alla partenza).

## Grafico
- Candele con medie 20/50, bande di Bollinger e **volumi**; sotto, RSI e MACD
- **Supporti (S) e resistenze (R)**: livelli dove il prezzo si è girato almeno 2 volte nelle ultime 300 candele
- **Pattern a candela** (pallini): martello, stella cadente, inglobamento rialzista/ribassista, stella del mattino/della sera. Li usa solo la strategia 6
- **Frecce**: operazioni dei conti virtuali. Toccando una freccia o un pallino compare la spiegazione
- **Andamento dei conti**: curva del saldo di ogni strategia confrontata con compra e tieni

## Analisi combinata (solo statistiche, non tocca i conti)
Per le 6 strategie di base, sul periodo scelto (7, 14, 30 o 60 giorni):
- **Gruppi di strategie**: per ogni coppia, terna, gruppo da 4 o da 5 strategie, quante volte sono state d'accordo (tutte rialziste o tutte ribassiste) e quante volte il prezzo è poi andato davvero in quella direzione dopo 1, 4 e 24 ore. Esempio: d'accordo 50 volte, avverate 30, quindi 60%
- **Vantaggio**: percentuale del gruppo meno quante volte il prezzo va comunque in quella direzione (riferimento). I gruppi sono ordinati per vantaggio
- **Regge?**: vantaggio di almeno 5 punti sia nella prima sia nella seconda metà del periodo (filtro contro i risultati dovuti al caso)
- **Adesso**: per ogni moneta, i gruppi d'accordo in questo momento con il loro storico
- **Quante strategie d'accordo** (qualsiasi) e **coppie** che la pensano allo stesso modo

Si aggiorna all'apertura e poi ogni ora mentre la pagina è aperta.

## Da sapere
- Il bot lavora **solo mentre la pagina è aperta**. Alla riapertura recupera da solo le candele perse (fino a circa 60 giorni).
- I conti sono salvati **nel browser del dispositivo**: tablet e PC hanno conti separati. Se cancelli i dati del browser, i conti si azzerano: usa ogni tanto **Esporta** per fare un backup.
- Ogni intervallo di candele (5 min, 15 min, 1 ora, 4 ore) ha i suoi conti.
- 1 USDT è trattato come 1 €.
