---
title: Privacybeleid van WindowSafe
lang: nl
---

# Privacybeleid van WindowSafe

**Automatisch vertaalde tekst. In geval van twijfel geldt de Engelse versie: https://felixvonvollmer-png.github.io/windowsafe-privacy/privacy-en.html**

Versie 0.1.1 · Laatst bijgewerkt: 27 november 2026

WindowSafe is een Firefox-add-on die een lokale veiligheidskopie bewaart van je gewone vensters en tabbladen, zodat je een verloren venster weer kunt openen. Deze pagina legt in gewone woorden uit wat de add-on opslaat en wat niet.

**Kort gezegd:** WindowSafe werkt alleen op je computer. Het heeft geen servers, geen accounts, geen tracking en geen analyses, en de add-on zelf stuurt nergens iets naartoe.

## Wat WindowSafe opslaat

Voor je gewone Firefox-vensters slaat het op:

- de adressen (URL's) en titels van je geopende tabbladen en hun volgorde
- tabbladgroepen, en of een tabblad vastgezet of gedempt is
- de container van een tabblad (als je Firefox-containers gebruikt)
- venstergrootte en -positie
- de vensternaam en de venstergroep die je in WindowSafe toewijst

## Waar het wordt opgeslagen

- **In je Firefox-profiel**, in de eigen opslag van de add-on (een IndexedDB-database), plus kortlevende sessiemarkeringen.
- **Als bestanden**: een dagelijkse back-up in je Firefox-downloadmap (submap `WindowSafe`) en exports die je zelf maakt op een plek naar keuze.

Deze opgeslagen gegevens en bestanden zijn **niet versleuteld**. Ze bevatten adressen en titels van tabbladen, die gevoelig kunnen zijn (bijvoorbeeld adressen van interne of persoonlijke pagina's). Bewaar de bestanden op de plek waar je ook andere persoonlijke bestanden bewaart.

## Wat WindowSafe nooit opslaat

- privévensters (de add-on mag daarin niet draaien)
- pagina-inhoud
- wachtwoorden
- cookies (zie de opmerking over machtigingen hieronder)
- browsegeschiedenis
- alles wat je op webpagina's typt

## Geen verzending

WindowSafe stuurt je gegevens nergens naartoe. De add-on bevat geen netwerkverzoeken, laadt geen externe code en geeft in zijn manifest "geen gegevensverzameling" aan. Importeren leest alleen een bestand dat je kiest en vervangt of verwijdert nooit bestaande gegevens.

## Machtigingen en waarom ze nodig zijn

- `tabs`: vensters en tabbladen lezen (adres, titel, volgorde, vastgezette status) om ze op te slaan en weer te openen.
- `tabGroups`: tabbladgroepen opslaan en herstellen.
- `sessions`: vensters markeren met de eigen markeringen van Firefox, zodat een venster na een herstart weer wordt herkend.
- `storage`, `unlimitedStorage`: het lokale register bijhouden; grote profielen hebben meer nodig dan het standaardquotum.
- `alarms`: de dagelijkse back-up en nieuwe pogingen plannen zonder de add-on voortdurend te laten draaien.
- `downloads`: de dagelijkse back-up en je exports als bestanden schrijven en alleen de eigen back-upbestanden van WindowSafe beheren.
- `contextualIdentities`: je containerlijst lezen, zodat een venster in de juiste container wordt heropend.
- `cookies`: Firefox geeft de container van een tabblad alleen met deze machtiging. WindowSafe gebruikt haar alleen daarvoor en leest, bewaart of wijzigt nooit cookies.

WindowSafe vraagt geen toegang tot websites.

## Je gegevens verwijderen

- **De add-on verwijderen** wist de opslag van de add-on in je profiel.
- **Back-upbestanden** in de downloadmap (submap `WindowSafe`) en **exports** zijn gewone bestanden. Ze worden niet verwijderd als je de add-on verwijdert; verwijder ze zelf.

## Externe links (alleen als je klikt)

WindowSafe bevat twee links. Er wordt niets benaderd tenzij je erop klikt.

- **Feedback**: opent een Google-formulier. Wat je daar invult, gaat naar de ontwikkelaar en wordt door Google verwerkt; het privacybeleid van Google is van toepassing. Het formulier vraagt niet om een e-mailadres; voer geen persoonlijke gegevens in en niets wat je niet wilt delen.
- **Doneren**: opent PayPal. Het privacybeleid van PayPal is van toepassing; WindowSafe ontvangt geen betaalgegevens.

## Kinderen

WindowSafe is een algemeen hulpprogramma en is niet op kinderen gericht. Het verzamelt van niemand persoonsgegevens.

## Wijzigingen

Als dit beleid verandert, wordt de nieuwe versie samen met de add-on gepubliceerd en wordt de datum hierboven bijgewerkt.

## Contact

Gebruik voor vragen, foutmeldingen en ideeën het feedbackformulier: https://forms.gle/yt7xFvQc5UJGzPXV7

Het formulier vraagt niet om een e-mailadres of andere persoonlijke gegevens. Voer er geen in.

---

[English](privacy-en.html) · [Deutsch](privacy-de.html) · [All languages](index.html)
