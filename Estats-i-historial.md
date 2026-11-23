# Estats i historial

## Estats d'un ordinador

Cada ordinador està sempre en **un** d'aquests quatre estats:

| Estat (a la web) | Valor intern | Significat |
|---|---|---|
| Al magatzem | `emmagatzemat` | Disponible, no el té ningú. És l'estat inicial d'un ordinador nou. |
| Assignat | `assignat` | Cedit a un alumne. |
| En reparació | `reparacio` | Fora de circulació temporalment. |
| De baixa | `de baixa` | Retirat de l'inventari (avariat sense arreglar, perdut…). Es pot restaurar. |

```mermaid
stateDiagram-v2
    state "Al magatzem" as Magatzem
    state "Assignat" as Assignat
    state "En reparació" as Reparacio
    state "De baixa" as Baixa

    [*] --> Magatzem: alta
    Magatzem --> Assignat: assignar
    Assignat --> Assignat: assignar a un altre alumne
    Assignat --> Magatzem: retirar / baixa de l'alumne / l'alumne en rep un altre
    Magatzem --> Reparacio: enviar a reparar
    Assignat --> Reparacio: enviar a reparar
    Reparacio --> Magatzem: marcar com a reparat
    Magatzem --> Baixa: donar de baixa
    Assignat --> Baixa: donar de baixa
    Reparacio --> Baixa: donar de baixa
    Baixa --> Magatzem: restaurar
```

Un ordinador només es pot assignar des del magatzem o des d'un altre alumne. Si és en reparació o de baixa, primer s'ha de tornar al magatzem.

## Estats d'un alumne

| Estat | Significat |
|---|---|
| `actiu` | Alumne del centre. Pot tenir com a màxim un ordinador. |
| `de baixa` | Ja no és al centre. No pot tenir ordinador; es pot reactivar. |

## L'historial

L'historial és un **registre que només creix**: cada moviment d'un ordinador hi afegeix una línia, i cap línia no es modifica ni s'esborra. Així sempre es pot reconstruir qui tenia cada ordinador i quan.

Cada entrada guarda: l'**acció**, la **data i hora**, l'**ordinador** i, si n'hi ha, l'**alumne** implicat.

### Accions

| Text a la web | Valor intern | Quan s'apunta |
|---|---|---|
| Assignat | `assignat` | Un ordinador s'assigna a un alumne. |
| Retirat | `retirat` | En assignar, l'ordinador es treu de l'alumne que el tenia (perquè va a un altre alumne, o perquè l'alumne n'estrena un altre). |
| Retirat | `retirat (emmagatzemat)` | Es retira amb *Retirar i guardar al magatzem*. |
| Retirat per reparar | `retirat (reparació)` | S'envia a reparar un ordinador que tenia un alumne. |
| Retirat per baixa de l'equip | `retirat (baixa)` | Es dona de baixa un ordinador que tenia un alumne. |
| Retirat per baixa de l'alumne | `retirat (baixa alumne)` | Es dona de baixa l'alumne que el tenia. |
| Emmagatzemat | `emmagatzemat` | Torna al magatzem després de retirar-lo. |
| Enviat a reparació | `reparacio` | Entra a reparació. |
| Emmagatzemat després de reparació | `emmagatzemat (reparació)` | Es marca com a reparat. |
| Donat de baixa | `de baixa` | L'ordinador es dona de baixa. |
| Restaurat al magatzem | `restaurat` | Un ordinador de baixa es restaura. |

Una sola acció a la web pot generar **més d'una** entrada. Per exemple, enviar a reparar un ordinador assignat apunta *Retirat per reparar* i *Enviat a reparació*, totes dues amb el nom de l'alumne.

El filtre per acció de la pàgina d'historial agrupa pel text: filtrar per «Retirat» mostra tant `retirat` com `retirat (emmagatzemat)`.

### Què no queda a l'historial

L'historial és dels **ordinadors**: cada entrada ha d'anar lligada a un ordinador. Per això no s'hi apunten:

- les altes d'ordinadors i d'alumnes (es veuen a la llista de «recents» del formulari),
- els canvis de dades d'un alumne (nom, curs, correu…),
- la reactivació d'un alumne.

La baixa d'un alumne sí que hi surt, però només si tenia ordinador (com a *Retirat per baixa de l'alumne*).
