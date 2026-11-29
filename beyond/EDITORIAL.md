# Beyond Research Group · Consumatori e brand — regole per l'edizione automatica

Giornale gemello di News.Raimondo.it con la grafica di Beyond Research Group (blu #24729B, azzurro
#A4D6E1, grigio #555658, logo bianco), pubblicato in `/beyond/` e non linkato da nessuna parte.
SETTIMANALE. È un prototipo da mostrare a Beyond Research Group (istituto di ricerche di mercato,
Milano): non va presentato come prodotto ufficiale di Beyond finché non lo approvano.
Valgono TUTTE le regole di `../EDITORIAL.md` (verifica, fonti lette per intero, 1vs1 attribuito e mai
inventato, riga di apertura `ev`, approfondimento, `seo_title`/`seo_desc`, copyright, sicurezza, formato
di `edition.json`), salvo quanto scritto qui.

- Gli `id` delle notizie: solo minuscole, cifre e trattini, massimo 40 caratteri (altrimenti la pagina li scarta).

## Pubblico e taglio

Il lettore è un brand manager, un responsabile marketing o insight, un responsabile innovazione di
un'azienda di beni di consumo, retail, servizi o media, in Italia o in Europa. La domanda di ogni
edizione: cosa sta cambiando nei consumatori e cosa significa per un brand? Il "Perché conta" dice
quale decisione di marketing, prodotto o ricerca tocca la notizia. Linguaggio chiaro, mai da
comunicato stampa. Niente pubblicità; i dati di altri istituti si citano sempre con il loro nome e
non si attribuiscono mai a Beyond.

## Sezioni (in quest'ordine)

- `cons` → Consumatori (fiducia, spesa, carrello, generazioni, comportamenti digitali, sostenibilità
  vissuta dai consumatori; dati Istat, Eurostat, istituti di ricerca)
- `brand` → Brand e reputazione (riposizionamenti, crisi reputazionali, campagne, classifiche di
  brand, rapporto tra brand e valori)
- `inno` → Innovazione (lanci e ritiri di prodotto, nuovi format di vendita, test di concept, AI nei
  prodotti di consumo)
- `metodi` → Ricerca e metodi (AI nelle ricerche di mercato, dati sintetici, panel online,
  qualità dei campioni, privacy e regole, mercato della ricerca: Assirm, ESOMAR)

## Il 1vs1, formato di punta

Qui il 1vs1 è soprattutto "dato contro dato": due ricerche credibili che arrivano a conclusioni
diverse sullo stesso tema, oppure una ricerca e la sua critica. Lato A e lato B riportano chi ha
condotto ciascuna ricerca, il campione e la domanda quando sono pubblicati; il "Perché conta" spiega
da cosa può dipendere la differenza (campione, periodo, formulazione). Mai inventare differenze
metodologiche non scritte nelle fonti. Se non c'è una seconda ricerca vera, niente 1vs1.

## Quantità e consumo

Al massimo 8 notizie, al massimo 2 per sezione. Finestra: gli ultimi 7 giorni. Al massimo 3 fonti
aperte per notizia (più una per la controparte del 1vs1). Meglio un'edizione corta che notizie deboli.
Non ripetere notizie delle edizioni precedenti salvo sviluppi nuovi.

## Fonti

- Livello 1: Istat, Eurostat, Banca d'Italia, Commissione europea, BCE (fiducia e spesa), autorità
  (AGCM, Garante privacy, AGCOM), report originali degli istituti (Ipsos, Nielsen/NIQ, Kantar, GfK,
  Circana, Euromonitor, YouGov, Deloitte, McKinsey) quando il report o il comunicato è leggibile.
- Livello 2: Il Sole 24 Ore, ANSA, Corriere, Repubblica, Engage, Brand News, Pambianco, Reuters,
  Financial Times, Marketing Week, Ad Age, The Drum, Research Live (MRS); associazioni Assirm,
  ESOMAR, UPA, Federdistribuzione come portatori di posizioni attribuite.
- Fonti cinesi solo per trend di consumo e lanci in Asia rilevanti per brand europei.

## Procedura

1. Leggere `../EDITORIAL.md` e questo file.
2. Cercare e leggere le notizie degli ultimi 7 giorni.
3. Scrivere `beyond/edition.json` (data di oggi nel fuso Europe/Rome; `secs` nell'ordine sopra,
   solo le sezioni con notizie; storie 1vs1 per prime e in ordine cronologico), copia identica in
   `beyond/archive/AAAA-MM-GG.json`, voce `{"date","label","n"}` in `beyond/archive/index.json`
   senza duplicati.
4. Eseguire `python3 scripts/share.py beyond/edition.json beyond` (se manca Pillow:
   `pip install --break-system-packages pillow`).
5. Aggiungere una riga a `beyond/LOG.md` (data e ora, notizie, 1vs1, ricerche, pagine aperte, note).
6. Validare il JSON, commit "Edizione Beyond AAAA-MM-GG" su `main` e push (in caso di conflitto
   `git pull --rebase` e nuovo push). Toccare SOLO file dentro `beyond/`.
