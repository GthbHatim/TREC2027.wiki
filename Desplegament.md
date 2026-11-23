# Desplegament

Com deixar la web funcionant de manera estable perquè la faci servir el centre. Abans, fes la [[Posada en marxa]] en local per assegurar-te que tot va.

En producció la web s'executa amb **gunicorn**, no amb `run.py`. El repositori ja porta un `Procfile`:

```
web: gunicorn app:app --bind 0.0.0.0:$PORT
```

`app:app` vol dir «del paquet `app`, agafa l'objecte `app`» (la instància de Flask creada a `app/__init__.py`).

## Opció A: Railway (la que fa servir El Foix)

[Railway](https://railway.com) llegeix el `Procfile`, instal·la el `requirements.txt` i dona HTTPS automàticament.

1. Crea un projecte nou a Railway.
2. Afegeix-hi una base de dades **PostgreSQL**.
3. Afegeix un servei des del teu repositori de GitHub (el teu *fork* de `TREC2027`).
4. A les **variables** del servei web, posa:

   | Variable | Valor |
   |---|---|
   | `DATABASE_URL` | `${{Postgres.DATABASE_URL}}` (referència a la base de dades del mateix projecte) |
   | `AUTH_USER` | el nom d'usuari que vulguis |
   | `AUTH_PASSWORD` | una contrasenya forta |
   | `SECRET_KEY` | una clau aleatòria (`python -c "import secrets; print(secrets.token_hex(32))"`) |

   `PORT` no cal posar-la: la posa Railway.
5. Crea l'extensió `unaccent` a la base de dades. Connecta-t'hi amb `psql` (fent servir la URL pública que mostra Railway a la base de dades) o des de la consola de consultes del panell, i executa:

   ```sql
   CREATE EXTENSION IF NOT EXISTS unaccent;
   ```
6. A *Settings → Networking*, genera un domini públic.
7. Obre el domini i entra amb l'usuari i la contrasenya.

Cada `git push` a la branca configurada torna a desplegar la web.

## Opció B: un servidor propi del centre

Per a un servidor Linux (una màquina virtual del centre, per exemple):

1. Instal·la PostgreSQL, crea la base de dades i l'extensió com a la [[Posada en marxa]].
2. Clona el repositori, crea l'entorn virtual i instal·la les dependències.
3. Posa les variables al `.env` (o com a variables d'entorn del servei).
4. Arrenca gunicorn:

   ```bash
   gunicorn app:app --bind 127.0.0.1:8000 --workers 2
   ```
5. Posa-hi davant un servidor web (nginx, Caddy…) que faci de *proxy* cap a `127.0.0.1:8000` i serveixi la web per **HTTPS**.
6. Fes que gunicorn arrenqui sol amb el sistema (un servei de `systemd`, per exemple).

## HTTPS és obligatori

La web fa servir autenticació HTTP *Basic*: el navegador envia l'usuari i la contrasenya a cada petició. Sense HTTPS viatgen sense xifrar i qualsevol a la mateixa xarxa els podria veure. Railway ja dona HTTPS; en un servidor propi, l'ha de posar nginx o Caddy (Caddy ho fa sol amb Let's Encrypt).

Més detalls a [[Seguretat i dades personals]].

## Altres plataformes

Qualsevol plataforma que entengui un `Procfile` (Render, Fly.io, Heroku…) hauria de funcionar igual. Una trampa habitual: alguns proveïdors donen la URL de la base de dades començant per `postgres://`. SQLAlchemy només accepta `postgresql://`, així que, si passa, canvia el principi de la URL a mà quan la posis a `DATABASE_URL`.

## Primer cop que arrenca

En arrencar, la web executa `db.create_all()`, que **crea les taules que falten**. No cal fer res més. Ara bé, `create_all()` no modifica taules que ja existeixen: si canvies el model, mira [[Manteniment]].
