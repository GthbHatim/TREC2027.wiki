# Personalització

Què cal canviar per fer servir la web en un altre centre. Tot és en uns pocs fitxers; no cal tocar la lògica.

> Recorda la llicència [CC BY-NC-SA 4.0](https://github.com/GthbHatim/TREC2027/blob/main/LICENSE): si publiques la teva versió modificada, ha de citar l'autor original i portar la mateixa llicència.

## Resum ràpid

| Què | On |
|---|---|
| Cursos | `app/models.py` → `CURSOS` |
| Domini del correu dels alumnes | `app/ruteshtml.py` → `errors_alumne()` i `app/templates/alumnes/_camps.html` |
| Nom del centre i de la web | `app/templates/base.html` i `app/templates/benvinguda.html` |
| Enllaç del logo i del peu | `app/templates/base.html` |
| Logo / icona | `app/static/favicon.svg` |
| Colors | `app/static/css/foix.css` |
| Textos dels estats i de l'historial | `app/models.py` → `ESTATS_ORDINADOR`, `ACCIONS_HISTORIAL` |
| Dades de prova | `generador.py`, `examples/csv/` |

## Cursos

A `app/models.py`:

```python
CURSOS = ["1r ESO", "2n ESO", "3r ESO", "4t ESO", "1r Batx", "2n Batx"]
```

Afegeix-hi o treu-ne els que calgui (per exemple, cicles formatius: `"1r CFGM"`, `"2n CFGM"`…). Aquesta llista alimenta els desplegables i la validació: un alumne no es pot guardar amb un curs que no hi sigui.

Si treus un curs que ja tenen alumnes guardats, aquests alumnes es continuaran veient, però no se'ls podrà editar sense canviar-los de curs.

## Domini del correu

La web obliga que el correu de l'alumne sigui del domini del centre. A `app/ruteshtml.py`, a la funció `errors_alumne()`:

```python
if not alumne_email.endswith("@elfoix.cat"):
    errors.append("El correu ha de ser del domini @elfoix.cat.")
```

Canvia `@elfoix.cat` (a les dues línies) pel domini del teu centre. Canvia també el text d'exemple del camp, a `app/templates/alumnes/_camps.html`:

```html
placeholder="26nomcognom@elfoix.cat"
```

## Nom del centre i de la web

A `app/templates/base.html`:

- `<title>… | Gestió El Foix</title>`: el nom que surt a la pestanya del navegador.
- L'enllaç i el text del logo de la capçalera (`Institut El Foix` i l'adreça `https://agora.xtec.cat/ieselfoix/`).
- El peu de pàgina: `Gestió el Foix` i l'enllaç de la llicència.

A `app/templates/benvinguda.html`, el text de benvinguda («Inventari de portàtils de l'Institut El Foix…»).

## Logo

`app/static/favicon.svg` fa de logo a la capçalera i d'icona a la pestanya. Substitueix-lo per un SVG amb el logo del teu centre (mantenint el nom del fitxer, o canviant-lo també a `base.html`).

## Colors

Els colors són a l'inici de `app/static/css/foix.css`, com a variables de DaisyUI. Cada una té un valor per al tema clar i un per al fosc:

```css
--color-primary: light-dark(#3F6B1F, #9BC45E);
```

Els més importants:

| Variable | On es veu |
|---|---|
| `--color-primary` | Botons principals, enllaç actiu del menú |
| `--color-secondary` | Estat «Assignat» |
| `--color-accent` | Estat «En reparació», avisos |
| `--color-base-100/200/300` | Fons i vores |
| `--color-base-content` | Text |

Comprova que el text continuï llegint-se bé sobre els fons nous, en clar i en fosc.

La tipografia (Raleway) es carrega des de Google Fonts a `base.html` i s'aplica a `foix.css`.

## Textos dels estats i de l'historial

A `app/models.py`, `ESTATS_ORDINADOR` i `ACCIONS_HISTORIAL` són diccionaris `"valor intern": "text a la web"`.

- **Pots canviar el text** de la dreta sense problema (per exemple, `"emmagatzemat": "Disponible"`).
- **No canviïs la clau** de l'esquerra: és el que hi ha guardat a la base de dades i el que fa servir el codi. Si la canvies, els registres antics deixaran de reconèixer-se.

## Codi SACE

El camp `sace` és el codi de l'etiqueta d'inventari dels equips (el model l'anomena així perquè és el que fa servir El Foix). Si el teu centre fa servir un altre codi, pots fer-lo servir en aquest camp i canviar només l'etiqueta i l'ajuda del formulari a `app/templates/ordinadors/afegir.html` («Codi SACE», «El codi de l'etiqueta d'inventari…») i les capçaleres de les taules on surti.

## Dades de prova

`generador.py` crea alumnes inventats amb aquest format de correu: `<dues xifres de l'any><nom><cognom>@elfoix.cat`. Si el vols fer servir:

- Canvia el domini a la línia de l'`email`.
- Actualitza el diccionari `anys` (quin número correspon a cada curs) cada curs escolar, o adapta'l al format de correu del teu centre.
- Si has canviat `CURSOS`, canvia també la llista `cursos` i el diccionari `anys` d'aquest fitxer.

Els ordinadors de prova són a `examples/csv/ordinadors.csv`; es poden editar a mà.

## Idioma

Tota la interfície és en català i els textos són directament a les plantilles (`app/templates/`) i als missatges de `app/ruteshtml.py`. No hi ha sistema de traduccions: per canviar d'idioma, cal traduir aquests fitxers.
