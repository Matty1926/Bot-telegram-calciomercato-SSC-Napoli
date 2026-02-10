# ⚽ Napoli Calciomercato Bot

Un Bot Telegram scritto in Python progettato per aggregare e filtrare notizie in tempo reale riguardanti il **SSC Napoli**, il calciomercato e i ritiri estivi. Il bot raccoglie informazioni dalle principali testate sportive italiane tramite feed RSS.

## ✨ Funzionalità

Il bot offre diverse funzionalità per tenere i tifosi sempre aggiornati:

* **📰 Notizie Napoli:** Aggregazione delle ultime notizie specifiche sul Napoli (filtrate per parole chiave come *Conte*, *Kvaratskhelia*, *Azzurri*, ecc.) dalle ultime 24 ore.
* **💰 Calciomercato:** Aggiornamenti generali su trattative, acquisti e cessioni.
* **🔍 Ricerca Giocatori:** Possibilità di cercare notizie recenti (ultime 48h) su uno specifico calciatore (es. `/ricerca Osimhen`).
* **🏔️ Ritiri Estivi:** Sezione dedicata alle notizie su Dimaro e Castel di Sangro (ultime 72h) o informazioni generali sulle sedi.
* **📡 Multi-Sorgente:** Utilizza feed RSS affidabili tra cui *Gazzetta dello Sport, Corriere dello Sport, Di Marzio, TuttoSport, Calciomercato.com, SpazioNapoli, Napolipiu*.

## 🛠️ Tecnologie Utilizzate

* [Python 3](https://www.python.org/)
* [python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot) (Wrapper per le API di Telegram)
* [feedparser](https://github.com/kurtmckee/feedparser) (Parsing dei feed RSS)

## 📋 Prerequisiti

Prima di iniziare, assicurati di avere installato Python e le librerie necessarie.

### Librerie richieste
Crea un file `requirements.txt` con il seguente contenuto:
```text
python-telegram-bot
feedparser
