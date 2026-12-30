# accomio

**accomio** je webová aplikácia na vyhľadávanie a rezerváciu ubytovania. Návštevník môže vyhľadať hotely podľa miesta, termínu a počtu osôb, prezerať ich izby, vytvoriť rezerváciu a po prihlásení spravovať svoj účet a rezervácie.

Projekt vznikol ako autorský projekt v programe DofE v rokoch 2024 až 2025. Hotely a údaje zobrazené v aplikácii sú fiktívne.

## Funkcie

- vyhľadávanie ubytovania podľa lokality, dátumu a počtu hostí,
- prehliadanie detailov hotelov a dostupných izieb,
- vytváranie rezervácií a ich prehľad v používateľskom účte,
- registrácia, prihlásenie a úprava údajov účtu,
- recenzie a sekcia pre hotelových partnerov,
- používateľské rozhranie v slovenčine, angličtine a nemčine.

## Použité technológie

- PHP,
- MySQL cez rozšírenie `mysqli`,
- HTML, CSS a JavaScript,
- Apache pravidlá pre adresy bez prípony `.php` v súbore `.htaccess`.

Projekt nemá Composer ani Node.js manifest a neobsahuje automatizovaný testovací balík.

## Štruktúra repozitára

- `index.php` – úvodná stránka a zoznam hotelov,
- `search.php`, `search-hotel.php` – vyhľadávanie hotelov a izieb,
- `reservation.php` – proces rezervácie,
- `login.php`, `user.php`, `scripts/logout.php` – prihlásenie a správa účtu,
- `reviews.php`, `admin.php`, `partners.php` – recenzie, administrácia a partneri,
- `about.php`, `help.php`, `contact.php`, `terms.php`, `privacy.php` – informačné stránky,
- `styles/` – štýly, ikony, jazykové obrázky a obrázky hotelov,
- `scripts/basic.js` – skripty používateľského rozhrania,
- `.htaccess` – prepisovanie adries na PHP stránky.

## Lokálne spustenie

1. Nainštalujte lokálny webový server s PHP a MySQL (napríklad XAMPP). PHP musí mať povolené rozšírenie `mysqli`; Apache musí podporovať `.htaccess` a mať zapnuté prepisovanie adries (`mod_rewrite`).
2. Umiestnite repozitár do priečinka `accomio` pod koreňom dokumentov Apache, napríklad `htdocs/accomio`. Niektoré nastavenia ciest v `.htaccess` predpokladajú túto adresu.
3. Vytvorte MySQL databázu s názvom `accomio` a zabezpečte potrebné tabuľky a dáta.
4. Nastavte prihlasovacie údaje do databázy v PHP stránkach. Aktuálne sú v zdrojových súboroch nastavené lokálne predvolené údaje `localhost` / `root` / prázdne heslo; nepoužívajte ich na verejnom serveri.
5. Spustite Apache a MySQL a otvorte `http://localhost/accomio/`.

**Poznámka k databáze:** Repozitár neobsahuje SQL export, migrácie ani vzorové dáta. Samotné vytvorenie databázy preto nestačí na spustenie aplikácie; schému a obsah tabuliek treba dodať osobitne. Zdrojový kód používa napríklad tabuľky `hotels_info`, `hotels_rooms`, `bookings`, `customers`, `hotels_reviews` a `translations`.

## Licencia

Zdrojový kód a súbory sú vlastníctvom držiteľa autorských práv. Použitie, kopírovanie alebo úprava nie sú povolené bez predchádzajúceho písomného súhlasu. Podrobnosti sú v súbore [`LICENSE`](LICENSE).
