# Konzept Frankencontest Auswertesoftware

Erstellung eines webbasierten Uploads und einer Auswertung für den Frankencontest.

# Wunschlisten
## Logupload
- Cabrillo Logprüfung
- Kategorieprüfung
- Automatische Einsortierung in Kategorie (DO-Wertung)
- KW SSB
- KW SSB DO
- KW CW
- KW CW DO
- 144 MHz
- 432 MHz
- SWL
- QSO-Datum (in Bezug auf Kategorie)
- QSO-Zeiten (in Bezug auf Kategorie)
- Bestätigungsmail
- Logeinreicherübersicht (zur Kontrolle)
- Komplettes Löschen von Logs aus der DB möglich

Ziel: Nur vollständige und fehlerfreie Logs landen in der Auswertung
Sicherstellen, dass kein Unsinn getrieben wird / fremde Logs „überschrieben“ wird.

## Auswertung
- Auswertung über DB-View
	- nur aktuellste Logs pro Rufzeichen
- Ausschließen von Logs aus der Wertung (werden ignoriert)
- Erstellen einer Datenbank mit den QSOs
- Match-Überprüfung (QSO der Gegenstation vorhanden?)
    - +/- X Minuten QSO Abweichung
- Kein Match (Unique)
- Rufzeichen der Gegenstation gültig laut BNetzA / QRZ.com?
- DOKs gültig (Sonder-DOKs, NM, normale Distrikt-DOKs)
    - Vollständige [S-DOK-Liste](https://www.darc.de/fileadmin/filemounts/referate/sdok/SDOK_List.csv) bei DARC verfügbar
- Aufnehmen in Liste zur Prüfung (Freigabe/Streichung mit Grund)
- Fehler nur für eine Person anrechnen
- Wenn Gegenstation nicht eingereicht hat, wird Checklog generiert.
- Liste mit Filtern Unique/Fehler/etc.
- Liste nicht validierter QSOs
- Vorübergehende Auswertung während Logeinreichung noch aktiv ist

## Ergebnisliste
- Generieren der PDF Ergebnisliste getrennt nach Kategorie
- Erstellen einer ausführlichen Auswertung für die Webseite (inkl. Fehlerstatistiken)

## Urkundengenerierung
- Urkunden werden über den Contesthub generiert, hierfür wird nur CSV benötigt
    - Wie muss die aussehen? Beispiel
    - Generierung des CSV Files
- Auffüllen von Name aus BNetzA Daten
    - Done
- Manuelles editieren möglich (Clubstationen z.B.)
- UBN Datei generieren ([Beispielfile](https://cloud.xxxxxxxx.xyz/index.php/f/3748498))

## Admin Zugang
- Passwortgeschützt (webbasiert oder per DB)
- Email an einzelne/alle Einreicher senden
- Datei für Fehlercodes

## Web-Frontend

### Public 
- Ausschreibung
- Logupload Formular
- Liste der eingereichten Logs (aktuelles Jahr)
    - Nur Rufzeichen anzeigen
    - vgl. [Contesthub](https://dxhf2.darc.de/~frankenlog/user.cgi?fc=loglist&form=dist&lang=de)
- Ergebnislisten
    - 2024
    - 2023
	- …
- Urkunden (Link auf Distrikthub)
	- Historie
 
### Admin Zugang
- Eingereichte Logs mit Statistik
    - Ansehen und „Bearbeiten“ einzelner Logs
- Fehlerliste generieren
    - Bearbeitung der Fehlerliste (Live)
- Auswertung generieren
- Statistiken erzeugen

# Details
## Berechnung OV-Punkte
Nach Formel der [DARC Clubmeisterschaft](https://www.darc.de/fileadmin/_migrated/content_uploads/CM.pdf)
$$
\frac{99 \cdot (T-P)}{T-1}+1
$$
T = Anzahl Teilnehmerplätze
P = Belegter Platz

# Nice to have
- i18n

# Techstack
- Docker
- Backend
    - Typescript
- Frontend
    - Angular
    - Bootstrap (z.B. [ng-bootstrap](https://ng-bootstrap.github.io/#/home))

# TODO
- Attila
    - Reasoncodes Fehlerhafte QSOs
    - Aktuelle DOK Liste (dynamisch) vom DARC => Peter dg4nbi
- Anton
    - Docker-Container
    - Build-Pipeline
- Dennis
    - Collaboration Platform (Gitlab)
    - VM anlegen für builds

# Vorabauswertung
- [HSW-Contest HF-CW](https://cloud.xxxxxxxx.xyz/index.php/f/3748446)
- [HSW-Contest HF-SSB](https://cloud.xxxxxxxx.xyz/index.php/f/3748453)

# Linksammlung
- https://github.com/mcules/contest_result_analyzer