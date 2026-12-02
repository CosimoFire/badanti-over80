# Badanti e anziani – Radar QN

Badanti stimate (regolari Inps + stima degli irregolari) ogni 100 residenti con 80 anni e più.

- `mappa-province/` – mappa coropletica per provincia
- `cartogramma-regioni/` – cartogramma a quadrati per regione

Dati: `data/province.csv`, `data/regioni.csv`.
Fonti: Inps, Osservatorio sui lavoratori domestici (badanti, 2025); Istat, popolazione residente al 1° gennaio 2025 (demo.istat.it) ed economia non osservata.
Metodo: irregolarità nazionale del 47% (scenario centrale), ripartita tra Nord, Centro e Mezzogiorno in proporzione al tasso di irregolarità Istat 2022 dell'intera economia (7,7 / 10 / 13,4) e ricalibrata sul totale nazionale.
nSardegna: i contratti regolari oltre l'intensità del resto d'Italia (8,53 ogni 100 over 80) sono attribuiti ai piani personalizzati L. 162/1998 e considerati senza irregolari; il tasso del Mezzogiorno si applica solo alla quota restante.

- `cartogramma-regolari/` – cartogramma per regione, solo badanti regolari Inps
- `tabella-stime/` – tabella per regione con regolari, irregolari stimate e intervallo
- `treemap-nazionalita/` – treemap delle badanti regolari per area di provenienza
- `barre-eta/` – barre delle badanti regolari per classe di età
- `pallini-storico/` – animazione bambini sotto i 10 anni e over 80, 1960-2025
