# Seguretat i dades personals

La web guarda dades de l'alumnat, majoritàriament **menors d'edat**: nom, correu, identificador i curs. Abans de fer-la servir amb dades reals, llegeix aquesta pàgina i parla-ho amb la direcció del centre.

## Com està protegida

- **Una sola porta d'entrada.** Totes les rutes, incloses les de l'API JSON, demanen usuari i contrasenya. La contrasenya no es guarda en text pla, sinó com a *hash* (Werkzeug).
- **Les accions que canvien dades són POST.** Cap enllaç (GET) modifica res.
- **Redirecció segura.** Després d'una acció, la web només torna a adreces internes (vegeu `tornar()` a [[Arquitectura]]).
- **Plantilles amb escapament automàtic.** Jinja2 escapa tot el que s'hi mostra, de manera que un nom amb codi HTML no s'executa.
- **Consultes amb SQLAlchemy.** No es construeix SQL a mà amb el que escriu l'usuari.
- **Secrets fora del codi.** Contrasenyes i claus van al `.env` o a les variables de la plataforma, mai al repositori.
- **Res no s'esborra** i l'historial no es pot modificar: queda traça de tots els moviments.

## Límits que cal conèixer

- **Un sol usuari compartit.** No hi ha comptes individuals ni rols: tothom qui té la contrasenya pot fer-ho tot, i l'historial no diu *qui* ha fet cada acció. Comparteix la contrasenya només amb qui gestioni els ordinadors i canvia-la quan algú deixi de fer-ho (només cal canviar `AUTH_PASSWORD` i reiniciar).
- **Cal HTTPS.** L'autenticació *Basic* envia la contrasenya a cada petició; sense HTTPS, viatja sense xifrar. Vegeu [[Desplegament]].
- **No hi ha botó de sortir.** El navegador recorda l'usuari fins que es tanca. En ordinadors compartits, tanca el navegador en acabar.
- **No hi ha límit d'intents.** Fes servir una contrasenya llarga.
- **Sense protecció CSRF específica.** Les cookies de tema es posen amb `SameSite=Lax`, però els formularis no porten testimoni CSRF. Amb un sol usuari intern el risc és baix; si s'obre a més gent, valdria la pena afegir-n'hi (per exemple, amb Flask-WTF).
- **`run.py` és només per a proves.** Arrenca amb `debug=True`, que no s'ha de fer servir mai en un servidor accessible des de la xarxa.

## Dades personals

Això són recomanacions generals, no assessorament legal. Per a dades de l'alumnat, el centre ha de seguir les indicacions del seu Departament d'Educació i del seu delegat de protecció de dades.

- **Guarda només el necessari.** La web demana nom, curs, correu del centre i un identificador. No cal res més per gestionar els ordinadors.
- **Tria bé l'identificador.** Fes servir un codi intern del centre, no un document d'identitat.
- **On s'allotja.** Si fas servir un servei al núvol (com Railway), les dades es guarden als seus servidors. Comprova on són i que el centre ho pugui autoritzar; si no, desplega-la en un servidor propi.
- **Per a proves i demostracions, dades inventades.** Fes servir `generador.py` i els CSV d'`examples/` (vegeu [[Posada en marxa]]). No pugis mai dades reals al repositori ni a una instal·lació de proves.
- **Els Excel exportats també són dades personals.** Guarda'ls en un lloc segur i esborra'ls quan ja no calguin.
- **Alumnes que marxen.** La web els dona de baixa però no els esborra, per conservar l'historial. Si el centre ha d'eliminar dades antigues, s'ha de fer directament a la base de dades (vegeu [[Manteniment]]).
