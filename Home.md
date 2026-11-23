# Gestió El Foix — Wiki

**Gestió El Foix** és un portal web per portar l'inventari dels Chromebooks que un institut cedeix al seu alumnat: quins ordinadors hi ha, en quin estat són, qui en té cada un i tot l'historial de moviments.

Es va fer com a part pràctica d'un Treball de Recerca de batxillerat a l'Institut El Foix (curs 2026-2027), però està pensat perquè **qualsevol altre centre el pugui fer servir i adaptar**. Aquesta wiki és la documentació per fer-ho.

## Què pot fer

- Portar l'**inventari** d'ordinadors i el seu estat: assignat, al magatzem, en reparació o de baixa.
- Gestionar els **alumnes**: altes, edició, baixes i reactivacions.
- **Assignar** i retirar ordinadors (des d'un formulari o des de la fila de cada equip o alumne).
- Consultar l'**historial** de tots els moviments, amb cerca i filtres.
- Veure la **fitxa** de cada ordinador i de cada alumne, amb la seva línia de temps.
- **Exportar** les dades a Excel.

Res no s'esborra mai de debò: els ordinadors i els alumnes es *donen de baixa* i es poden recuperar, i l'historial només creix.

## Per on començar

| Si ets… | Llegeix |
|---|---|
| Qui l'ha d'instal·lar per provar-lo | [[Posada en marxa]] |
| Qui l'ha de deixar funcionant per al centre | [[Desplegament]] i [[Seguretat i dades personals]] |
| Qui l'ha d'adaptar a un altre institut | [[Personalització]] |
| Qui el farà servir cada dia (coordinació TIC, secretaria…) | [[Guia per als usuaris]] i [[Estats i historial]] |
| Qui vol entendre o modificar el codi | [[Arquitectura]], [[Model de dades]] i [[Referència de rutes]] |

Si alguna cosa no funciona, mira [[Problemes freqüents]]. Per a còpies de seguretat i limitacions conegudes, [[Manteniment]].

## Tecnologia en una línia

Python + Flask + SQLAlchemy sobre PostgreSQL; plantilles Jinja2 amb Tailwind CSS i DaisyUI. **Sense JavaScript propi**: menús, diàlegs i tema clar/fosc funcionen només amb HTML i CSS.

## Llicència

[CC BY-NC-SA 4.0](https://github.com/GthbHatim/TREC2027/blob/main/LICENSE). Es pot fer servir i modificar per a qualsevol ús **no comercial**, citant-ne l'autor i compartint les modificacions amb la mateixa llicència. Per a usos comercials, cal demanar-ne permís.
