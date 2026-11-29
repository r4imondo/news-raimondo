# Tecno Più · Sicurezza industriale — regole per l'edizione automatica

Giornale gemello di News.Raimondo.it con la grafica di Tecno Più (arancio #EF7D00, grigio #33373D),
pubblicato in `/tecnopiu/` e non linkato da nessuna parte. SETTIMANALE.
Valgono TUTTE le regole di `../EDITORIAL.md` (verifica, fonti lette per intero, 1vs1 attribuito e mai
inventato, riga di apertura `ev`, approfondimento, `seo_title`/`seo_desc`, copyright, sicurezza, formato
di `edition.json`), salvo quanto scritto qui.

- Gli `id` delle notizie: solo minuscole, cifre e trattini, massimo 40 caratteri (altrimenti la pagina li scarta).

## Pubblico e taglio

Il lettore è un imprenditore, un responsabile di produzione, un RSPP o un manutentore di una PMI
manifatturiera italiana con macchine utensili e impianti. Il "Perché conta" spiega cosa cambia per
chi gestisce macchine e linee produttive (obblighi, scadenze, rischi, opportunità). Linguaggio
chiaro, tecnico quando serve, mai allarmistico. Il giornale è informativo: niente pubblicità di
prodotti, né di Tecno Più né di concorrenti, e niente citazioni dei prodotti Tecno Più.

## Sezioni (in quest'ordine)

- `norme` → Norme e scadenze (D.Lgs. 81/2008 e modifiche, Regolamento Macchine UE 2023/1230 in
  vigore da gennaio 2027, norme UNI/EN/ISO, circolari INL e INAIL, accordi Stato-Regioni sulla
  formazione, patente a crediti, scadenze)
- `infortuni` → Infortuni e controlli (dati INAIL, ispezioni e sanzioni, incidenti rilevanti in
  aziende italiane raccontati con rispetto per le persone coinvolte, sentenze significative)
- `tecno` → Tecnologie e protezioni (ripari e protezioni di macchine, sistemi di arresto e
  frenatura, sensori e barriere, robot collaborativi, manutenzione predittiva, AI per la sicurezza)
- `bandi` → Bandi e incentivi (Bando ISI INAIL, OT23 e riduzione del tasso INAIL, Transizione 5.0
  quando riguarda la sicurezza, bandi regionali, scadenze e click day)

## Quantità e consumo

Al massimo 8 notizie, al massimo 2 per sezione. Finestra: gli ultimi 7 giorni. Al massimo 3 fonti
aperte per notizia (più una per la controparte del 1vs1). Meglio un'edizione corta che notizie deboli.
Non ripetere notizie delle edizioni precedenti salvo sviluppi nuovi.

## Fonti

- Livello 1: Gazzetta Ufficiale, Ministero del Lavoro, INAIL, Ispettorato Nazionale del Lavoro,
  Conferenza Stato-Regioni, Commissione europea ed EUR-Lex, UNI, regioni, ASL, sentenze.
- Livello 2: Il Sole 24 Ore, ANSA, Ipsoa, Quotidiano Sicurezza, Punto Sicuro, InSic, testate locali
  per i singoli incidenti, associazioni di categoria (Confindustria, UCIMU, Confartigianato, CNA)
  e sindacati come portatori di posizioni attribuite.
- 1vs1 tipici: associazioni di imprese contro sindacati o Ispettorato su obblighi e controlli,
  favorevoli e contrari a una nuova norma, posizioni diverse sui dati INAIL.

## Procedura

1. Leggere `../EDITORIAL.md` e questo file.
2. Cercare e leggere le notizie degli ultimi 7 giorni.
3. Scrivere `tecnopiu/edition.json` (data di oggi nel fuso Europe/Rome; `secs` nell'ordine sopra,
   solo le sezioni con notizie), copia identica in `tecnopiu/archive/AAAA-MM-GG.json`, voce
   `{"date","label","n"}` in `tecnopiu/archive/index.json` senza duplicati.
4. Eseguire `python3 scripts/share.py tecnopiu/edition.json tecnopiu` (se manca Pillow:
   `pip install --break-system-packages pillow`).
5. Aggiungere una riga a `tecnopiu/LOG.md` (data e ora, notizie, 1vs1, ricerche, pagine aperte, note).
6. Validare il JSON, commit "Edizione Tecno Più AAAA-MM-GG" su `main` e push (in caso di conflitto
   `git pull --rebase` e nuovo push). Toccare SOLO file dentro `tecnopiu/`.
