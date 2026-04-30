Drazen Strok

Neka ovo bude proizvoljan tekst

Značenje i svrha .gitignore datoteke:
- održavanje "čistog" repozitorija tako što sprječava praćenje nepotrebnih ili osjetljivih podataka
      a) Spriječava nered
      b) Štiti privatnost
      c) Povećava efikasnost

Svaki redak u datoteci predstavlja "uzorak" (pattern) za podudaranje.
*.log – ignorira sve datoteke koje završavaju s .log.
temp/ – ignorira cijelu mapu pod nazivom temp i sav njen sadržaj.
/config.json – ignorira specifičnu datoteku samo u korijenu projekta.
