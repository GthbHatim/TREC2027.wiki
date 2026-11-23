# Problemes freqüents

### `function unaccent(character varying) does not exist`

Falta l'extensió a la base de dades. Connecta't a **la mateixa base de dades** que fa servir la web i executa:

```sql
CREATE EXTENSION IF NOT EXISTS unaccent;
```

### `RuntimeError: Either 'SQLALCHEMY_DATABASE_URI' or 'SQLALCHEMY_BINDS' must be set`

No troba `DATABASE_URL`. Comprova que el fitxer es diu exactament `.env` (no `.env.txt`), que és a la carpeta arrel del projecte (al costat de `run.py`) i que la variable està ben escrita.

### `AttributeError: 'NoneType' object has no attribute 'encode'` en arrencar

Falta `AUTH_PASSWORD` al `.env` o a les variables de la plataforma.

### `sqlalchemy.exc.NoSuchModuleError: Can't load plugin: sqlalchemy.dialects:postgres`

La URL de la base de dades comença per `postgres://`. Canvia-la a `postgresql://`.

### `connection refused` / `password authentication failed`

- PostgreSQL no està en marxa (a Linux: `sudo systemctl start postgresql`).
- L'usuari, la contrasenya o el nom de la base de dades de `DATABASE_URL` no coincideixen amb els que vas crear.

### `temp_import.py` falla amb `duplicate key value violates unique constraint`

La base de dades ja té dades. L'script només funciona sobre una base de dades buida. Per tornar a començar en local:

```sql
DROP DATABASE gestio_foix;
CREATE DATABASE gestio_foix OWNER gestio;
\c gestio_foix
CREATE EXTENSION IF NOT EXISTS unaccent;
```

### En crear un alumne o un ordinador nou des de la web surt «Ja existeix…» però no hi és

Si has importat dades amb `id` fixats sense reajustar els comptadors, PostgreSQL intenta fer servir un `id` que ja existeix. `temp_import.py` ja ho fa al final; si has importat d'una altra manera, executa:

```sql
SELECT setval('alumne_id_seq', (SELECT MAX(id) FROM alumne));
SELECT setval('ordinador_id_seq', (SELECT MAX(id) FROM ordinador));
SELECT setval('historial_id_seq', (SELECT MAX(id) FROM historial));
```

### El navegador no para de demanar la contrasenya

L'usuari o la contrasenya no coincideixen amb `AUTH_USER` i `AUTH_PASSWORD`. Distingeixen majúscules. Si els has canviat, cal **reiniciar** la web perquè els llegeixi.

### La web es veu sense colors ni estils

El navegador no pot carregar Tailwind o DaisyUI des del CDN: comprova la connexió a Internet o si el filtre de contingut del centre bloqueja `cdn.jsdelivr.net`.

### Els menús o els diàlegs surten mal col·locats o no s'obren

El navegador és massa antic per a l'API *Popover* o el *CSS anchor positioning*. Actualitza'l (Chrome i Edge recents funcionen; és el que porten els Chromebooks).

### Les hores de l'historial surten desplaçades

El servidor fa servir una altra zona horària. Vegeu «Hora del servidor» a [[Manteniment]].

---

No hi és el teu problema? Obre una *issue* al [repositori](https://github.com/GthbHatim/TREC2027/issues) amb el missatge d'error complet.
