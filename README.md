# Kantine nettside

Dette er en nettside for skolekantina på Akademiet, laget med Flask.

## Sidene

- Hjem: velkomsttekst og lenker til de andre sidene.
- Meny: ukens meny fra mandag til fredag.
- Varer: faste varer med bilde, navn og pris.
- Kontakt: telefon, e-post og åpningstider.
- Registrer: skjema der nye kunder lager en bruker.
- Logg inn: skjema der kunden logger inn med brukernavn og passord.

## Om koden

I app.py har jeg en rute for hver side. Menyen og varene ligger som lister i kantinedata.py og vises med for-løkker. Alle sidene arver fra base.html, som har toppmenyen og bunnteksten. Designet ligger i static/style.css.

### Registrering og innlogging

Kundene lagres i MySQL-tabellen `kunder` (kunde_id, navn, brukernavn, passord). Funksjonen `get_conn()` lager en forbindelse til databasen.

- `/register` henter navn, brukernavn og passord fra skjemaet og lagrer kunden med `INSERT`. Fordi `INSERT` endrer databasen, må endringen lagres med `conn.commit()`.
- `/login` sjekker brukernavn og passord med en `SELECT`-spørring. `fetchone()` gir en tuppel med navnet, eller `None` hvis ingen kunde passer. Stemmer det, vises velkomstsiden med navnet, ellers vises en feilmelding. `SELECT` endrer ingenting, så her trengs ingen `commit()`.

## Kjøre prosjektet

1. Installer pakkene: `pip install flask mysql-connector-python`
2. Lag tabellen i MySQL:

```sql
CREATE TABLE kunder (
    kunde_id INT PRIMARY KEY AUTO_INCREMENT,
    navn VARCHAR(255),
    brukernavn VARCHAR(255) UNIQUE,
    passord VARCHAR(255)
);
```

3. Kopier `config_eksempel.py` til `config.py` og fyll inn din egen databasebruker, passord og database. `config.py` lastes ikke opp til GitHub.
4. Kjør app.py og åpne http://127.0.0.1:5000 i nettleseren.

Laget av Marius
