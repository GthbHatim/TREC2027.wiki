# Manteniment

## Còpies de seguretat

### Exportació a Excel (des de la web)

Menú **⋯ → Exportar a Excel**. Genera `backup_DIA_HORA.xlsx` amb un full per taula. És còmode i no cal accés al servidor, però:

- és una còpia **per llegir**: la web no té cap opció per tornar a importar aquest Excel;
- no guarda els identificadors interns (`id`), així que no serveix per reconstruir la base de dades exactament igual.

### Còpia de la base de dades (recomanada)

Per poder restaurar-ho tot, fes còpies amb les eines de PostgreSQL:

```bash
# Fer la còpia
pg_dump "$DATABASE_URL" -Fc -f gestio_$(date +%F).dump

# Restaurar-la (a una base de dades buida)
pg_restore -d "$DATABASE_URL" --no-owner gestio_2026-11-23.dump
```

A Railway, la base de dades també té còpies de seguretat al panell. En qualsevol cas, guarda'n alguna fora de la plataforma.

Una bona pauta: una còpia a l'inici de curs, abans de les assignacions massives, i una a final de curs.

## Inici de curs

La web no fa «pas de curs» automàtic. Cada setembre:

1. Edita el curs dels alumnes que continuen (o fes-ho directament a la base de dades si són molts).
2. Dona de baixa els alumnes que han marxat: el seu ordinador tornarà al magatzem.
3. Dona d'alta l'alumnat nou.

Si el centre fa servir un format de correu amb l'any (com El Foix), revisa també el diccionari `anys` de `generador.py` (vegeu [[Personalització]]).

## Canviar el model de dades

En arrencar, la web fa `db.create_all()`, que **només crea taules noves**: no afegeix columnes a taules existents ni en canvia el tipus. Si modifiques `app/models.py` en una instal·lació que ja té dades, tens dues opcions:

- Fer el canvi a mà amb SQL (`ALTER TABLE …`) abans de desplegar el codi nou.
- Activar **Flask-Migrate** (ja és a `requirements.txt`, però no està configurat): `flask db init`, `flask db migrate`, `flask db upgrade`. Cal registrar-lo a `app/__init__.py` amb `Migrate(app, db)`.

Fes sempre una còpia de la base de dades abans.

## Esborrar dades de debò

La web no esborra res a propòsit. Si s'ha de fer (per exemple, eliminar alumnes que van marxar fa anys), cal fer-ho a la base de dades i en aquest ordre, perquè l'historial apunta a alumnes i ordinadors:

1. Esborrar o anonimitzar les entrades d'`historial` d'aquests alumnes (posant `alumne_id` a `NULL`, per exemple).
2. Esborrar els alumnes.

Fes una còpia abans.

## Actualitzar dependències

Les versions estan fixades a `requirements.txt`. Per actualitzar-les:

```bash
pip install --upgrade -r requirements.txt   # o paquet per paquet
pip freeze > requirements.txt
```

Prova-ho en local abans de desplegar. Tailwind (`@tailwindcss/browser@4`) i DaisyUI (`daisyui@5`) es carreguen des del CDN fixats a la versió major, així que reben actualitzacions menors sols.

## Limitacions conegudes

- **Noms d'alumne únics.** La base de dades no admet dos alumnes amb el mateix nom i cognoms exactes. Si passa, cal diferenciar-los (per exemple, amb el segon cognom).
- **Camps de 50 caràcters** per al nom, el correu i l'identificador.
- **Un sol usuari** i sense registre de *qui* fa cada acció (vegeu [[Seguretat i dades personals]]).
- **Sense importació** des d'Excel o CSV a la web: les altes massives s'han de fer amb un script (com `temp_import.py`) o amb l'API JSON.
- **Ordinadors: no es poden editar les dades** (SACE, número de sèrie, model) des de la web; només des de l'API JSON o la base de dades.
- **Depèn de CDN**: sense Internet al navegador, la web es veu sense estils.
- **Hora del servidor.** Les dates de l'historial fan servir l'hora local del servidor; si el servidor és en una altra zona horària (UTC és habitual al núvol), les hores poden sortir desplaçades. Normalment es pot corregir posant la variable d'entorn `TZ=Europe/Madrid` al servei.
- **Fitxers que sobren:** `config.py` és buit i `app/templates/exemples_document/` són proves d'aprenentatge de plantilles; no es fan servir.
