# Posada en marxa

Aquesta pàgina explica com fer funcionar la web **al teu ordinador** per provar-la. Per deixar-la en marxa per a tot el centre, després llegeix [[Desplegament]].

## Què necessites

- **Python** 3.12 o més nou (s'ha desenvolupat amb 3.13).
- **Git**.
- **PostgreSQL** (s'ha provat amb la 17). No funciona amb SQLite: les cerques fan servir l'extensió `unaccent`, que és pròpia de PostgreSQL.

## 1. Instal·lar els programes

**Windows** (PowerShell):

```powershell
winget install -e --id Python.Python.3.13 --accept-package-agreements --accept-source-agreements
winget install -e --id Git.Git --accept-package-agreements --accept-source-agreements
winget install -e --id PostgreSQL.PostgreSQL.17 --accept-package-agreements --accept-source-agreements
```

Tanca i torna a obrir PowerShell perquè trobi els programes nous.

**Linux** (Fedora):

```bash
sudo dnf install -y git python3 postgresql-server postgresql-contrib
sudo postgresql-setup --initdb
sudo systemctl enable --now postgresql
```

A Ubuntu/Debian: `sudo apt install git python3 python3-venv postgresql postgresql-contrib`.

**macOS** (amb [Homebrew](https://brew.sh)):

```bash
brew install git python postgresql@17
brew services start postgresql@17
```

## 2. Crear la base de dades

Obre la consola de PostgreSQL (a Linux, `sudo -u postgres psql`; a Windows, l'aplicació *SQL Shell (psql)*; a macOS, `psql postgres`) i executa:

```sql
CREATE USER gestio WITH PASSWORD 'canvia-aquesta-contrasenya';
CREATE DATABASE gestio_foix OWNER gestio;
\c gestio_foix
CREATE EXTENSION IF NOT EXISTS unaccent;
```

L'extensió `unaccent` és **obligatòria**: fa que una cerca de «antonia» trobi «Antònia». Sense ella, les pàgines d'alumnes, ordinadors, historial i inici donen error.

> L'extensió s'ha de crear **dins** de la base de dades `gestio_foix` (per això hi ha el `\c gestio_foix` abans).

Les taules no cal crear-les: la web les crea sola el primer cop que arrenca.

## 3. Descarregar el projecte i preparar l'entorn

```bash
git clone https://github.com/GthbHatim/TREC2027
cd TREC2027
python -m venv venv
```

Activa l'entorn virtual:

- Windows: `venv\Scripts\activate`
- Linux / macOS: `source venv/bin/activate`

I instal·la les dependències:

```bash
pip install -r requirements.txt
```

## 4. Crear el fitxer `.env`

A la carpeta `TREC2027`, crea un fitxer anomenat `.env`:

```env
DATABASE_URL=postgresql://gestio:canvia-aquesta-contrasenya@localhost/gestio_foix
AUTH_USER=admin
AUTH_PASSWORD=una-contrasenya-per-entrar-a-la-web
SECRET_KEY=enganxa-aqui-una-clau-aleatoria
```

| Variable | Per a què serveix |
|---|---|
| `DATABASE_URL` | On és la base de dades. Format: `postgresql://usuari:contrasenya@servidor/base_de_dades`. |
| `AUTH_USER` | Nom d'usuari per entrar a la web. |
| `AUTH_PASSWORD` | Contrasenya per entrar a la web. |
| `SECRET_KEY` | Clau per signar la sessió (els missatges d'avís que surten després d'una acció). Ha de ser llarga i aleatòria. |

Per generar la `SECRET_KEY`:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

Les quatre variables són obligatòries: si en falta alguna, la web no arrenca (vegeu [[Problemes freqüents]]).

El `.env` ja és al `.gitignore`. **No el pugis mai a GitHub.**

## 5. Carregar dades de prova (opcional)

La carpeta `examples/csv` té 45 alumnes i uns quants ordinadors **inventats**:

```bash
python temp_import.py
```

Tingues en compte que:

- Només s'ha d'executar **amb la base de dades buida**. Els registres porten l'`id` fixat; si ja n'hi ha, fallarà per claus duplicades.
- Al final reajusta els comptadors d'`id` de PostgreSQL perquè els registres que creïs després des de la web no xoquin amb els importats.

Si vols uns altres alumnes inventats, executa abans `python generador.py`. **Sobreescriu** `examples/csv/alumnes.csv` amb 45 alumnes nous, fets amb la llibreria Faker.

## 6. Arrencar la web

```bash
python run.py
```

Obre <http://127.0.0.1:5000> i entra amb l'`AUTH_USER` i l'`AUTH_PASSWORD` del `.env`. El navegador els demanarà en una finestra pròpia.

`run.py` arrenca el servidor de desenvolupament de Flask (amb `debug=True`): serveix per provar, **no** per deixar-lo obert a la xarxa del centre. Per a això, [[Desplegament]].

## Navegador

Cal un navegador actualitzat (Chrome, Edge, Safari o Firefox recents). Els menús i diàlegs fan servir l'API *Popover* i *anchor positioning* de CSS en lloc de JavaScript; en navegadors antics poden no sortir ben col·locats.

També cal **connexió a Internet** des del navegador: Tailwind, DaisyUI i les fonts es carreguen des de CDN.
