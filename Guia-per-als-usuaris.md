# Guia per als usuaris

Com es fa servir la web dia a dia. No cal saber programar.

## Entrar

En obrir la web, el navegador demana un **usuari i una contrasenya**. Són els que ha configurat qui l'ha instal·lat. Hi ha un sol usuari per a tothom que gestiona els ordinadors.

## La barra de dalt

- **Inici, Ordinadors, Alumnes, Historial**: les seccions principals. En pantalles petites són dins del menú **⋯**.
- **Assignar**: obre el formulari per donar un ordinador a un alumne.
- **Nou**: afegir un ordinador o un alumne.
- **⋯** (menú): *Exportar a Excel* i el **tema** (com el sistema, clar o fosc). El tema queda guardat al navegador durant un any.

Després de cada acció apareix un missatge a dalt de la pàgina: verd si ha anat bé, taronja si és un avís (per exemple, «aquest ordinador ja està de baixa») i vermell si hi ha hagut un error.

## Inici

Un resum de l'inventari: quants ordinadors hi ha **assignats**, **al magatzem**, **en reparació** i **de baixa**. Clicant una targeta vas a la llista d'ordinadors filtrada per aquell estat. A sota hi ha dreceres a les accions més habituals.

## Ordinadors

La llista de tots els ordinadors, ordenada pel codi SACE.

- **Cerca**: busca pel codi SACE, el número de sèrie, el model o el nom de l'alumne que el té. No distingeix majúscules ni accents en els noms.
- **Filtre per estat**: mostra només els d'un estat, amb el recompte de cada un.

Cada fila té un menú **⋯** amb les accions possibles segons l'estat de l'ordinador (els que són al magatzem tenen, a més, un botó **Assignar** directe):

| Acció | Quan surt | Què fa |
|---|---|---|
| Veure la fitxa | Sempre | Dades de l'ordinador i tota la seva línia de temps. |
| Assignar | Al magatzem | Porta al formulari d'assignar amb l'ordinador ja triat. |
| Assignar a un altre alumne | Assignat | El mateix, per passar-lo a un altre alumne. |
| Retirar i guardar al magatzem | Assignat | El retira de l'alumne i el torna al magatzem. |
| Enviar a reparar | Al magatzem o assignat | Si el tenia un alumne, se li retira. |
| Marcar com a reparat | En reparació | Torna al magatzem. |
| Donar de baixa… | Qualsevol estat menys de baixa | Demana confirmació. Si el tenia un alumne, se li retira. |
| Restaurar al magatzem | De baixa | Torna al magatzem. |

Donar de baixa **no esborra** l'ordinador: deixa de comptar com a disponible, però es pot restaurar i el seu historial es conserva.

### Afegir un ordinador (Nou → Ordinador)

- **Codi SACE**: el codi de l'etiqueta d'inventari (per exemple `CAT004141`). No es pot repetir.
- **Número de sèrie**: el del fabricant. No es pot repetir.
- **Model**: el formulari suggereix els models que ja hi ha a l'inventari, perquè s'escriguin sempre igual.
- **Assignar-lo a** (opcional): només hi surten alumnes actius que encara no tenen ordinador.

El SACE i el número de sèrie es guarden sempre en majúscules. A la dreta es veuen els últims cinc ordinadors afegits.

## Alumnes

La llista d'alumnes, ordenada per nom.

- **Cerca**: pel nom, l'identificador, el correu, o pel SACE, el número de sèrie o el model del seu ordinador.
- **Filtres**: *amb ordinador*, *sense ordinador* (només alumnes actius) i *de baixa*. També es pot filtrar per **curs**.

Accions de cada alumne (menú **⋯**): veure la fitxa, editar les dades, assignar o canviar d'ordinador, donar de baixa i reactivar.

Quan un alumne es **dona de baixa** (perquè marxa del centre, per exemple), la web demana confirmació i el seu ordinador se li retira i torna al magatzem automàticament. L'alumne no s'esborra: es pot **reactivar**.

### Afegir un alumne (Nou → Alumne)

- **Nom i cognoms**: no pot haver-hi dos alumnes amb el mateix nom exacte.
- **Curs**: s'ha de triar de la llista.
- **Identificador**: un codi únic de l'alumne (el que faci servir el centre).
- **Correu del centre**: ha de ser del domini del centre. No es pot repetir.
- **Ordinador** (opcional): si l'ordinador triat ja el tenia un altre alumne, se li retira i s'assigna al nou; la web t'ho avisa.

Si alguna dada és incorrecta o repetida, el formulari torna a sortir amb el que havies escrit i el missatge d'error.

## Assignar

Tria un **ordinador** (només surten els que són al magatzem o assignats) i un **alumne** (només els actius) i prem *Assignar*.

La web s'encarrega de la resta:

- Si l'ordinador era d'un altre alumne, se li retira.
- Si l'alumne ja tenia un altre ordinador, aquest torna al magatzem.
- Tot queda apuntat a l'historial.

Si entres a *Assignar* des de la fila d'un ordinador o d'un alumne, ja vindrà triat.

## Historial

Tots els moviments, del més recent al més antic: assignacions, retirades, reparacions, baixes i restauracions, amb la data i l'hora. Es pot **cercar** (per alumne o per ordinador) i **filtrar per tipus d'acció**.

L'historial **no es pot editar ni esborrar**. Què vol dir cada acció: [[Estats i historial]].

## Fitxes

Clicant el codi SACE d'un ordinador o el nom d'un alumne arribes a la seva **fitxa**: les dades, l'estat actual i la línia de temps dels seus moviments (amb dates relatives com «fa 3 dies»).

## Exportar a Excel

Menú **⋯ → Exportar a Excel**. Marca quines taules vols (ordinadors, alumnes, historial) i es descarrega un fitxer `backup_DIA_HORA.xlsx` amb un full per taula. Va bé com a còpia de seguretat o per treballar les dades fora de la web. Vegeu [[Manteniment]].
