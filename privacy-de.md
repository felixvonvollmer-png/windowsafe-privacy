---
title: WindowSafe Datenschutzerklärung
lang: de
---

# WindowSafe Datenschutzerklärung

[English version](privacy-en.html)


Version 0.1.1 · Stand: 29. November 2026

WindowSafe ist ein Firefox-Add-on, das eine lokale Sicherheitskopie Ihrer normalen Fenster und Tabs anlegt, damit Sie ein verlorenes Fenster wieder öffnen können. Diese Seite erklärt in einfachen Worten, was gespeichert wird und was nicht.

**Kurz gesagt:** WindowSafe arbeitet nur auf Ihrem Rechner. Es gibt keine Server, keine Konten, kein Tracking und keine Analyse, und das Add-on selbst sendet nichts irgendwohin.

## Was WindowSafe speichert

Für Ihre normalen Firefox-Fenster werden gespeichert:

- die Adressen (URLs) und Titel der offenen Tabs sowie ihre Reihenfolge
- Tabgruppen und ob ein Tab angeheftet oder stumm geschaltet ist
- der Container eines Tabs (wenn Sie Firefox-Container nutzen)
- Fenstergröße und -position
- der Fenstername und die Fenstergruppe, die Sie in WindowSafe vergeben

## Wo es gespeichert wird

- **In Ihrem Firefox-Profil**, im eigenen Speicher des Add-ons (eine IndexedDB-Datenbank), dazu kurzlebige Sitzungsmarken.
- **Als Dateien**: ein tägliches Backup im Download-Ordner von Firefox (Unterordner `WindowSafe`) sowie Exporte, die Sie selbst an einem Ort Ihrer Wahl anlegen.

Gespeicherte Daten und Dateien sind **nicht verschlüsselt**. Sie enthalten Adressen und Titel von Tabs, die sensibel sein können (zum Beispiel Adressen interner oder persönlicher Seiten). Bewahren Sie die Dateien dort auf, wo Sie andere persönliche Dateien aufbewahren.

## Was WindowSafe nie speichert

- private Fenster (das Add-on ist dort nicht zugelassen)
- Seiteninhalte
- Passwörter
- Cookies (siehe Hinweis bei den Berechtigungen)
- den Verlauf
- Eingaben auf Webseiten

## Keine Übermittlung

WindowSafe sendet Ihre Daten nirgendwohin. Das Add-on enthält keine Netzwerkzugriffe, lädt keinen Code nach und erklärt im Manifest „keine Datenerhebung“. Der Import liest nur eine von Ihnen gewählte Datei ein und ersetzt oder löscht nie vorhandene Daten.

## Berechtigungen und wofür sie gebraucht werden

- `tabs`: liest Fenster und Tabs (Adresse, Titel, Reihenfolge, angeheftet), um sie zu sichern und wieder zu öffnen.
- `tabGroups`: sichert und stellt Tabgruppen wieder her.
- `sessions`: versieht Fenster mit Markierungen von Firefox, damit ein Fenster nach einem Neustart wiedererkannt wird.
- `storage`, `unlimitedStorage`: halten die lokale Aufzeichnung; große Profile brauchen mehr als das Standardkontingent.
- `alarms`: plant das tägliche Backup und erneute Versuche, ohne das Add-on dauernd laufen zu lassen.
- `downloads`: schreibt das tägliche Backup und Ihre Exporte als Dateien und verwaltet nur die eigenen Backup-Dateien von WindowSafe.
- `contextualIdentities`: liest Ihre Container-Liste, damit ein Fenster im richtigen Container geöffnet wird.
- `cookies`: Firefox liefert den Container eines Tabs nur mit dieser Berechtigung. WindowSafe nutzt sie nur dafür und liest, speichert oder ändert nie Cookies.

WindowSafe verlangt keinen Zugriff auf Webseiten.

## Daten löschen

- **Das Entfernen des Add-ons** löscht den Speicher des Add-ons in Ihrem Profil.
- **Backup-Dateien** im Download-Ordner (Unterordner `WindowSafe`) und **Exporte** sind normale Dateien. Sie werden beim Entfernen des Add-ons nicht gelöscht; löschen Sie sie selbst.

## Externe Links (nur auf Ihren Klick)

WindowSafe enthält zwei Links. Ohne Ihren Klick wird nichts kontaktiert.

- **Feedback**: öffnet ein Google-Formular. Ihre Eingaben dort gehen an den Entwickler und werden von Google verarbeitet; es gilt die Datenschutzerklärung von Google. Das Formular fragt nicht nach einer E-Mail-Adresse; bitte geben Sie keine persönlichen Daten und nichts ein, was Sie nicht mitteilen möchten.
- **Spenden**: öffnet PayPal. Es gilt die Datenschutzerklärung von PayPal; WindowSafe erhält keine Zahlungsdaten.

## Kinder

WindowSafe ist ein allgemeines Werkzeug und richtet sich nicht an Kinder. Es erhebt von niemandem personenbezogene Daten.

## Änderungen

Ändert sich diese Erklärung, wird die neue Fassung zusammen mit dem Add-on veröffentlicht und das Datum oben angepasst.

## Kontakt

Für Fragen, Fehlermeldungen und Ideen nutzen Sie bitte das Feedback-Formular: https://forms.gle/yt7xFvQc5UJGzPXV7

Das Formular fragt weder nach einer E-Mail-Adresse noch nach anderen persönlichen Daten. Bitte geben Sie keine ein.
