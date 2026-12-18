# nationalpark-media

Hosting dei file e coda delle pubblicazioni programmate di National Park (@nationalparksila + Pagina Facebook «National Park - Natura & Relax»).
Un `.json` in `coda/` esce da solo alla sua ora (vedi `coda/LEGGIMI.md`); il workflow `pubblica.yml`
controlla ogni 10 minuti e archivia in `pubblicati/` con i link.
Secret della repo: `META_PAGE_TOKEN`, `META_PAGE_ID`, `META_IG_USER_ID`.
