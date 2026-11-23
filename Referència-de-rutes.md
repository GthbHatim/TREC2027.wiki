# Referència de rutes

Totes les rutes demanen l'usuari i la contrasenya (autenticació HTTP *Basic*).

## Web (HTML) — `app/ruteshtml.py`

### Pàgines

| Mètode | Ruta | Funció | Paràmetres |
|---|---|---|---|
| GET | `/` | `index` | Redirigeix a `/benvingut`. |
| GET | `/benvingut` | `benvingut` | Inici amb el recompte per estat. |
| GET | `/ordinadors/html/veure` | `veure_ordinadors` | `?q=` cerca, `?estat=` filtre. |
| GET | `/ordinadors/html/<id>` | `fitxa_ordinador` | Fitxa i historial d'un ordinador. |
| GET | `/ordinadors/html/formulari` | `formulari_ordinadors` | Formulari d'alta. |
| GET | `/alumnes/html/veure` | `veure_alumnes` | `?q=` cerca, `?estat=amb\|sense\|baixa`, `?curs=`. |
| GET | `/alumnes/html/<id>` | `fitxa_alumne` | Fitxa i historial d'un alumne. |
| GET | `/alumnes/html/formulari` | `formulari_alumnes` | Formulari d'alta. |
| GET | `/alumnes/html/<id>/editar` | `editar_alumne_html` | Formulari d'edició. |
| GET | `/historial/html/veure` | `veure_historial` | `?q=` cerca, `?accio=` text de l'acció. |
| GET | `/assignar/html/form` | `formulari_assignar` | `?ordinador_id=` i/o `?alumne_id=` per triar-los d'entrada. |
| GET | `/html/export` | `exportar` | Pàgina d'exportació. |

### Accions (formularis POST)

| Ruta | Funció | Què fa |
|---|---|---|
| `/ordinadors/nou/form` | `post_ordinador` | Alta d'ordinador (camps `sace`, `num_serie`, `model`, `alumne_id` opcional). |
| `/alumnes/nou/form` | `post_alumne` | Alta d'alumne (`nom`, `curs`, `identificador`, `email`, `ordinador_id` opcional). |
| `/alumnes/html/actualitzar/<id>` | `actualitzar_alumne_html` | Desa l'edició d'un alumne. |
| `/assignar/html` | `assignar_ordinador_html` | Assigna (`ordinador_id`, `alumne_id`). |
| `/ordinadors/html/<id>/emmagatzemar` | `emmagatzemar_ordinador_html` | Retira i guarda al magatzem, o marca com a reparat. |
| `/ordinadors/html/<id>/reparar` | `reparar_ordinador_html` | Envia a reparar. |
| `/ordinadors/html/<id>/baixa` | `baixa_ordinador_html` | Dona de baixa l'ordinador. |
| `/ordinadors/html/<id>/restaurar` | `restaurar_ordinador_html` | Restaura un ordinador de baixa. |
| `/alumnes/html/<id>/baixa` | `baixa_alumne_html` | Dona de baixa l'alumne (i li retira l'ordinador). |
| `/alumnes/html/<id>/restaurar` | `restaurar_alumne_html` | Reactiva un alumne. |
| `/html/export/action` | `exportar_post` | Descarrega l'Excel (caselles `ordinadors`, `alumnes`, `historial`). |
| `/tema` | `canviar_tema` | Desa el tema (`auto`, `clar`, `fosc`) en una cookie. |

Les accions sobre una fila accepten un camp `seguent` amb la pàgina on tornar (vegeu `tornar()` a [[Arquitectura]]).

Codis de resposta: les altes i edicions amb errors tornen el formulari amb **422**; si tot va bé, **redirigeixen** (302) amb un missatge.

## API JSON (primera versió) — `app/alumnes.py` i `app/ordinadorshistorial.py`

Es va fer al principi del projecte per provar el model amb Postman abans de tenir interfície. Continua funcionant, però **no està al mateix nivell que la web**:

- No valida el curs ni el domini del correu.
- Reparar, emmagatzemar i donar de baixa **no apunten res a l'historial**.
- Assignar no torna al magatzem l'ordinador antic de l'alumne.
- Donar de baixa un alumne no li retira l'ordinador.
- Un duplicat dona un error 500 en lloc d'un missatge.

Si la vols fer servir per a alguna integració, revisa aquestes diferències primer (o fes que cridi les mateixes funcions que la web: `assignar()`, `retirar_alumne()`, `apuntar()`).

| Mètode | Ruta | Cos (JSON) | Resposta |
|---|---|---|---|
| GET | `/alumnes` | — | `{"alumnes": [...]}` |
| POST | `/alumnes/nou` | `nom`, `identificador`, `curs`, `email` | 201 |
| POST | `/alumnes/bulk` | `{"alumnes": [ {...}, ... ]}` | 201 |
| PUT | `/alumnes/<id>/editar` | `nom`, `curs`, `email` (opcionals) | 200 / 404 |
| DELETE | `/alumnes/<id>/baixa` | — | 200 / 404 (baixa lògica) |
| GET | `/ordinadors` | — | `{"ordinadors": [...]}` |
| POST | `/ordinadors/nou` | `num_serie`, `sace`, `model` | 201 |
| POST | `/ordinadors/bulk` | `{"ordinadors": [ {...}, ... ]}` | 201 |
| PUT | `/ordinadors/<id>/editar` | `num_serie`, `sace`, `model` (opcionals) | 200 / 404 |
| PUT | `/ordinadors/<id>/reparacio` | — | 200 / 404 |
| PUT | `/ordinadors/<id>/emmagatzematge` | — | 200 / 404 |
| DELETE | `/ordinadors/<id>/baixa` | — | 200 / 404 (baixa lògica) |
| PATCH | `/ordinadors/<id>/assignar` | `alumne_id` | 200 / 404 |
| GET | `/historial` | — | `{"historial": [...]}` |

Exemple amb `curl`:

```bash
curl -u admin:contrasenya https://el-teu-domini/ordinadors
```
