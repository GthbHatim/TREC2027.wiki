# Arquitectura

Com està organitzat el codi, per a qui el vulgui entendre o modificar.

## Visió general

```mermaid
flowchart LR
    N[Navegador] -- "HTTP + usuari/contrasenya" --> F[Flask<br/>app/]
    F -- "SQLAlchemy" --> P[(PostgreSQL)]
    F -- "Jinja2" --> H[HTML]
    H --> N
    N -. "CSS i fonts" .-> C[CDN: Tailwind, DaisyUI,<br/>Google Fonts]
```

És una aplicació **renderitzada al servidor**: cada clic és una petició normal (GET per veure, POST per fer una acció) i Flask torna una pàgina HTML completa. No hi ha JavaScript propi ni API consumida des del navegador.

## Estructura de carpetes

```
TREC2027/
├── run.py                  # Arrencada en local (servidor de desenvolupament)
├── Procfile                # Arrencada en producció (gunicorn)
├── requirements.txt
├── generador.py            # Genera alumnes inventats (Faker)
├── temp_import.py          # Importa els CSV d'exemple a la base de dades
├── examples/csv/           # Dades de prova
├── misc/notes.txt          # Diari de desenvolupament del TdR
└── app/
    ├── __init__.py         # Crea l'app, la connexió a la BD i l'autenticació
    ├── extensions.py       # L'objecte `db` (Flask-SQLAlchemy)
    ├── models.py           # Taules + diccionaris d'estats, accions i cursos
    ├── ruteshtml.py        # Totes les pàgines i accions de la web
    ├── alumnes.py          # API JSON d'alumnes (primera versió)
    ├── ordinadorshistorial.py  # API JSON d'ordinadors i historial (primera versió)
    ├── static/
    │   ├── css/foix.css    # Colors i estils propis sobre Tailwind/DaisyUI
    │   ├── favicon.svg
    │   └── icons/          # Icones SVG de Lucide
    └── templates/
        ├── base.html       # Esquelet comú: capçalera, menú, missatges, peu
        ├── _macros.html    # Peces reutilitzables (estat, menús d'accions, diàlegs…)
        ├── benvinguda.html, assignar.html, export.html
        ├── alumnes/        # veure, afegir, editar, fitxa, _camps (camps del formulari)
        ├── ordinadors/     # veure, afegir, fitxa
        └── historial/      # veure
```

## Com arrenca

`app/__init__.py`:

1. Llegeix el `.env` (`python-dotenv`).
2. Crea l'app de Flask i hi configura `DATABASE_URL` i `SECRET_KEY`.
3. Prepara l'autenticació HTTP *Basic* amb un sol usuari (`AUTH_USER` / `AUTH_PASSWORD`, la contrasenya es guarda en memòria com a *hash*).
4. Registra un `before_request` que exigeix l'autenticació a **totes** les rutes.
5. Importa els models i els fitxers de rutes (que es registren sobre `app`).
6. Executa `db.create_all()` per crear les taules que faltin.

## Les dues capes de rutes

- **`ruteshtml.py`** és la web que es fa servir. Torna HTML, valida formularis, mostra missatges i apunta a l'historial.
- **`alumnes.py`** i **`ordinadorshistorial.py`** són una API JSON de la primera fase del projecte, feta per provar el model de dades abans de tenir interfície. No la fa servir cap pàgina. Vegeu les diferències a [[Referència de rutes]].

## Peces clau de `ruteshtml.py`

### Lògica de moviments

| Funció | Què fa |
|---|---|
| `apuntar(accio, ordinador_id, alumne_id=None)` | Afegeix una entrada a l'historial (sense fer *commit*). |
| `retirar_alumne(ordinador, accio)` | Si l'ordinador té alumne, apunta la retirada i el desvincula. Torna l'alumne que tenia. |
| `assignar(ordinador, alumne)` | Tota la lògica d'assignar: retira l'ordinador antic de l'alumne (i el torna al magatzem), retira l'ordinador de qui el tenia abans, l'assigna i ho apunta. |

Les rutes només combinen aquestes funcions i fan un únic `db.session.commit()` al final. Així, una acció o es guarda sencera o no es guarda.

### Cerca

`search_alumnes()` i `search_ordinadors()` afegeixen a una consulta els filtres de text. Fan servir `ILIKE` (sense distingir majúscules) i, per als noms, `unaccent()` de PostgreSQL (sense distingir accents). Es reutilitzen tant per a la llista com per als recomptes dels filtres, perquè els números quadrin amb la cerca.

`FILTRES` defineix els filtres de la llista d'alumnes (*amb*, *sense*, *baixa*) com a condicions de SQLAlchemy.

### Validació i errors

- `errors_alumne(form)` comprova nom, curs i domini del correu i torna la llista d'errors.
- Els duplicats (nom, correu, identificador, SACE, número de sèrie) els detecta la base de dades: la ruta fa `flush()`, captura `IntegrityError`, fa *rollback* i torna el formulari amb el missatge i el codi HTTP 422.

### Redirecció segura: `tornar()`

Després d'una acció, la web torna a la pàgina on eres. Cada formulari porta un camp ocult `seguent` amb l'adreça actual. `tornar()` només hi redirigeix si és una ruta **interna** (comença per `/`, no per `//` ni `/\`, i no té espais); si no, va a una pàgina per defecte. Això evita que algú pugui fer servir la web per redirigir cap a un altre lloc (*open redirect*).

### Ajudes per a les plantilles

| Nom | Tipus | Ús |
|---|---|---|
| `inject_tema` | *context processor* | Passa a totes les plantilles el tema (cookie `tema`), la ruta actual (`ara`) i els diccionaris `ESTATS` i `ACCIONS`. |
| `get_icon(nom, classe)` | funció global | Insereix una icona SVG de `static/icons/` directament a l'HTML. |
| `data` | filtre | `{{ h.data\|data }}` → `23/11/2026 21:30` |
| `fa` | filtre | `{{ h.data\|fa }}` → «avui», «ahir», «fa 3 dies», «fa 2 setmanes»… |

## Frontend sense JavaScript

- **Menús desplegables i diàlegs de confirmació**: atribut HTML `popover` i `popovertarget`, col·locats amb *CSS anchor positioning*.
- **Accions dels menús**: cada acció és un `<button type="submit" form="…">` que envia un `<form method="post">` ocult. Així les accions que canvien dades són sempre POST.
- **Suggeriments de model** en afegir un ordinador: `<datalist>`.
- **Tema clar/fosc**: un formulari que fa POST a `/tema`; el servidor desa una cookie i la plantilla posa `data-theme` a l'`<html>`. Els colors fan servir `light-dark()` de CSS.
- **Validació** al navegador amb `required`, `maxlength` i les classes `validator` de DaisyUI; la validació de debò es repeteix sempre al servidor.

## Dependències principals

| Paquet | Per a què |
|---|---|
| Flask | Servidor web i rutes |
| Flask-SQLAlchemy / SQLAlchemy 2 | Model de dades i consultes |
| psycopg2-binary | Connexió amb PostgreSQL |
| Flask-HTTPAuth | Usuari i contrasenya |
| python-dotenv | Llegir el `.env` |
| pandas + openpyxl | Exportar a Excel (i importar els CSV de prova) |
| Faker | Generar alumnes inventats |
| gunicorn | Servidor de producció |

`Flask-Migrate` és a `requirements.txt` però ara mateix no es fa servir (vegeu [[Manteniment]]).
