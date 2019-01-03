## Architektura
Root aplikace obsahuje následující soubory:
* **404.php** - stránka, na kterou je uživatel přesměrován po zadání špatné url adresy
* **category.php** - zobrazuje kategorizovaný seznam recenzí
* **index.php** - Domovská stránka
* **login.php** - přihlašovací formulář
* **logout.php** - odhlášení uživatele a následné přesměrování na domovskou stránku
* **post.php** - detail recenze
* **register.php** - registrační formulář

Dále se v rootu nachází složky:

* **assets/** - CSS styly, fonty, Javascript a obrázky pro layout
* **core/** - Šablony pro hlavičku a patičku stránky, menu atd. Definice funkcí a připojení k databázi
* **profile/** - uživatelské stránky pro správu recenzí a ostatní nastavení (viz dále)
* **uploads/** - ilustrační obrázky recenzí

### Profile/
Tato složka obsahuje soubor **index.php**, který slouží jako controller a zobrazuje obsah podle parametru v url.<br>
Podsložka **pages** obsahuje soubory s definicemi struktur jednotlivých uživatelských stránek.

## Obsluha formulářů

## Zabezpečení

## 