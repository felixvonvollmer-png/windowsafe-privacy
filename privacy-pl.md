---
title: Polityka prywatności WindowSafe
lang: pl
---

# Polityka prywatności WindowSafe

**Tekst przetłumaczony maszynowo. W razie wątpliwości obowiązuje wersja angielska: https://felixvonvollmer-png.github.io/windowsafe-privacy/privacy-en.html**

Wersja 0.1.1 · Ostatnia aktualizacja: 27 listopada 2026

WindowSafe to dodatek do Firefoksa, który przechowuje lokalną kopię bezpieczeństwa Twoich zwykłych okien i kart, dzięki czemu możesz ponownie otworzyć utracone okno. Ta strona prostymi słowami wyjaśnia, co dodatek zapisuje, a czego nie.

**W skrócie:** WindowSafe działa wyłącznie na Twoim komputerze. Nie ma serwerów, kont, śledzenia ani analityki, a sam dodatek nigdzie niczego nie wysyła.

## Co zapisuje WindowSafe

Dla Twoich zwykłych okien Firefoksa zapisuje:

- adresy (URL) i tytuły otwartych kart oraz ich kolejność
- grupy kart oraz informację, czy karta jest przypięta lub wyciszona
- kontener karty (jeśli używasz kontenerów Firefoksa)
- rozmiar i położenie okna
- nazwę okna i grupę okien, które przypisujesz w WindowSafe

## Gdzie jest to zapisywane

- **W Twoim profilu Firefoksa**, we własnej pamięci dodatku (baza danych IndexedDB), oraz w krótkotrwałych znacznikach sesji.
- **Jako pliki**: codzienna kopia zapasowa w folderze pobierania Firefoksa (podfolder `WindowSafe`) oraz eksporty, które sam tworzysz w wybranym miejscu.

Te zapisane dane i pliki **nie są szyfrowane**. Zawierają adresy i tytuły kart, które mogą być wrażliwe (na przykład adresy stron wewnętrznych lub osobistych). Przechowuj pliki tam, gdzie przechowujesz inne osobiste pliki.

## Czego WindowSafe nigdy nie zapisuje

- okien prywatnych (dodatek nie może w nich działać)
- zawartości stron
- haseł
- plików cookie (zob. uwaga o uprawnieniach poniżej)
- historii przeglądania
- niczego, co wpisujesz na stronach internetowych

## Brak przesyłania

WindowSafe nigdzie nie wysyła Twoich danych. Dodatek nie zawiera żądań sieciowych, nie ładuje zdalnego kodu i w swoim manifeście deklaruje „brak zbierania danych". Import tylko odczytuje wybrany przez Ciebie plik i nigdy nie zastępuje ani nie usuwa istniejących danych.

## Uprawnienia i dlaczego są potrzebne

- `tabs`: odczyt okien i kart (adres, tytuł, kolejność, stan przypięcia), aby je zapisać i ponownie otworzyć.
- `tabGroups`: zapisywanie i przywracanie grup kart.
- `sessions`: oznaczanie okien własnymi znacznikami Firefoksa, aby okno zostało rozpoznane ponownie po ponownym uruchomieniu.
- `storage`, `unlimitedStorage`: przechowywanie lokalnego zapisu; duże profile potrzebują więcej niż domyślny limit.
- `alarms`: planowanie codziennej kopii zapasowej i ponownych prób bez utrzymywania dodatku stale w działaniu.
- `downloads`: zapisywanie codziennej kopii zapasowej i Twoich eksportów jako plików oraz zarządzanie wyłącznie własnymi plikami kopii zapasowych WindowSafe.
- `contextualIdentities`: odczyt listy kontenerów, aby okno zostało otwarte ponownie we właściwym kontenerze.
- `cookies`: Firefox podaje kontener karty tylko z tym uprawnieniem. WindowSafe używa go wyłącznie w tym celu i nigdy nie odczytuje, nie zapisuje ani nie zmienia plików cookie.

WindowSafe nie prosi o dostęp do witryn internetowych.

## Usuwanie Twoich danych

- **Usunięcie dodatku** usuwa pamięć dodatku w Twoim profilu.
- **Pliki kopii zapasowych** w folderze pobierania (podfolder `WindowSafe`) oraz **eksporty** to zwykłe pliki. Nie są usuwane po usunięciu dodatku; usuń je samodzielnie.

## Linki zewnętrzne (tylko po kliknięciu)

WindowSafe zawiera dwa linki. Nic nie jest kontaktowane, dopóki ich nie klikniesz.

- **Opinia**: otwiera formularz Google. To, co tam wpiszesz, trafia do twórcy i jest przetwarzane przez Google; obowiązuje polityka prywatności Google. Formularz nie pyta o adres e-mail; nie podawaj danych osobowych ani niczego, czym nie chcesz się dzielić.
- **Darowizna**: otwiera PayPal. Obowiązuje polityka prywatności PayPal; WindowSafe nie otrzymuje żadnych danych płatniczych.

## Dzieci

WindowSafe to narzędzie ogólnego przeznaczenia i nie jest skierowane do dzieci. Nie zbiera danych osobowych od nikogo.

## Zmiany

Jeśli ta polityka ulegnie zmianie, nowa wersja zostanie opublikowana wraz z dodatkiem, a powyższa data zostanie zaktualizowana.

## Kontakt

W sprawie pytań, zgłoszeń błędów i pomysłów skorzystaj z formularza opinii: https://forms.gle/yt7xFvQc5UJGzPXV7

Formularz nie pyta o adres e-mail ani inne dane osobowe. Prosimy o ich niepodawanie.

---

[English](privacy-en.html) · [Deutsch](privacy-de.html) · [All languages](index.html)
