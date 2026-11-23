# Model de dades

Tres taules, definides a `app/models.py` amb SQLAlchemy 2 (`Mapped` / `mapped_column`).

```mermaid
erDiagram
    ALUMNE ||--o| ORDINADOR : "té (0 o 1)"
    ORDINADOR ||--o{ HISTORIAL : "moviments"
    ALUMNE |o--o{ HISTORIAL : "hi apareix"

    ALUMNE {
        int id PK
        string nom UK "50"
        string identificador UK "50"
        string curs "50"
        string email UK "50"
        string estat "actiu | de baixa"
    }
    ORDINADOR {
        int id PK
        string num_serie UK "50"
        string sace UK "50"
        string model "100"
        string estat "emmagatzemat | assignat | reparacio | de baixa"
        int alumne_id FK "nul·lable"
    }
    HISTORIAL {
        int id PK
        string accio "50"
        datetime data
        int ordinador_id FK
        int alumne_id FK "nul·lable"
    }
```

## `alumne`

| Camp | Tipus | Notes |
|---|---|---|
| `id` | enter | Clau primària. |
| `nom` | text (50) | **Únic.** Nom i cognoms. |
| `identificador` | text (50) | **Únic.** Codi de l'alumne al centre. |
| `curs` | text (50) | Un dels valors de `CURSOS`. |
| `email` | text (50) | **Únic.** Correu del centre, es guarda en minúscules. |
| `estat` | text (50) | `actiu` (per defecte) o `de baixa`. |

Relació: `alumne.ordinador` dona l'ordinador que té (o `None`).

## `ordinador`

| Camp | Tipus | Notes |
|---|---|---|
| `id` | enter | Clau primària. |
| `num_serie` | text (50) | **Únic.** Es guarda en majúscules. |
| `sace` | text (50) | **Únic.** Codi d'inventari. Es guarda en majúscules. |
| `model` | text (100) | |
| `estat` | text (20) | `emmagatzemat` (per defecte), `assignat`, `reparacio` o `de baixa`. |
| `alumne_id` | enter, opcional | Clau forana cap a `alumne`. Buit si no el té ningú. |

La relació «un alumne té com a màxim un ordinador» la manté el codi (`assignar()`), no la base de dades: no hi ha cap restricció d'unicitat sobre `alumne_id`.

## `historial`

| Camp | Tipus | Notes |
|---|---|---|
| `id` | enter | Clau primària. |
| `accio` | text (50) | Una clau de `ACCIONS_HISTORIAL`. |
| `data` | data i hora | S'omple sola amb l'hora del servidor en crear l'entrada. |
| `ordinador_id` | enter | Clau forana cap a `ordinador`. Obligatori. |
| `alumne_id` | enter, opcional | Clau forana cap a `alumne`. |

Totes les accions possibles: [[Estats i historial]].

## Decisions de disseny

- **Res no s'esborra.** Ni alumnes ni ordinadors s'eliminen de la base de dades: es canvia el camp `estat`. Així l'historial mai no queda apuntant a registres que ja no existeixen.
- **L'historial només s'afegeix.** No hi ha cap ruta que modifiqui o esborri entrades.
- **Sense dades duplicades.** El nom de l'alumne que té un ordinador no es copia enlloc: sempre es llegeix a través de la relació. Si canvia el nom de l'alumne, canvia a tot arreu.
- **Els textos visibles no són a la base de dades.** Es guarda el valor intern (`reparacio`) i la plantilla mostra el text (`En reparació`) amb els diccionaris de `models.py`.

## Constants de `models.py`

| Nom | Contingut |
|---|---|
| `ESTATS_ORDINADOR` | Valor intern → text de cada estat d'ordinador |
| `ACCIONS_HISTORIAL` | Valor intern → text de cada acció de l'historial |
| `CURSOS` | Llista de cursos vàlids |

Com canviar-les sense trencar res: [[Personalització]].
