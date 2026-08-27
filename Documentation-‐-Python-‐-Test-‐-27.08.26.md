# Prosjekt - Automatisk-backup Python skript.

![PythonLogo](https://duckduckgo.com/?q=Python+logo&t=brave&ia=images&iax=images&iai=https%3A%2F%2F1000logos.net%2Fwp-content%2Fuploads%2F2020%2F08%2FPython-Logo.png)

Dette prosjekten er om et enkelt Python-verktøy laget for å lage sikkerhetskopier automatisk av valgt mapper på en lokal server.

# Funksjon og krav

Følgende er funksjoner som er inkludert i en nåværende versjon.

Automatisk komprimering via [Python zip-file bibilotek.](https://www.python.org/)
Loggføring av alle handlinger i en tekstfil.
E-post melding dersom en feil oppstår.

# Installasjon og oppstart

Følg disse stegene for å sette opp prosjekten.

- Kopier eller klon kildekoden fra GitHub
- Installer nødvnedige avhengigheter.
- Kjør skriptet fra terminalen.

### Eksempel på kjøring

Bruk følgende kommando i terminalen for å state backupen manuelt:

python backup.py --source /data --target /backup