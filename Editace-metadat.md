Obrazovka pro editování metadat je rozdělena do tří sloupců. 

<img width="900" alt="editace" src="https://github.com/user-attachments/assets/6c7769ac-98cb-4086-9284-a51b67f0153c" />

V levém sloupci jsou náhledy jednotlivých stran, které lze přepnout do podoby seznamu. 

<img width="900" alt="seznam" src="https://github.com/user-attachments/assets/8b40e2fb-0908-4985-acf5-4b5eb5cbdebf" />

Pro větší přehled o struktuře dokumentu (zejména v případě více úrovní popisu) je možné zobrazit také stromovou strukturu. 

<img width="652" height="677" alt="strom" src="https://github.com/user-attachments/assets/b437e5ea-b582-401e-961f-c33b09b2a936" />

Při zobrazení stromové struktury je možné přesouvat jednotlivé strany pomocí drag & drop nebo funkce **posunout** (tři tečky). Po každém přesunutí objektu je třeba změny uložit.

<img width="775" height="290" alt="presunout" src="https://github.com/user-attachments/assets/56d2233c-3693-42ec-9231-cbfd04b3af33" />

## Zobrazení kapitol
Pokud je dokument rozdělen do kapitol, po označení konkrétní kapitoly je možné zobrazit jen tuto kapitoly se všemi stranami, které do ní patří.

<img width="682" height="422" alt="kapitoly" src="https://github.com/user-attachments/assets/f9fb97d8-6b1b-44b9-bbb2-1a59fec294cb" />


## Důvěryhodnost automaticky detekovaných metadat
Strana je v náhledech či seznamu označena barvou s nejnižší hodnotou důvěryhodnosti, kterou má některý z automaticky vyčtených údajů. Pokud tedy například číslo strany je vyčteno s důvěryhodností 95 % (zelená) a typ strany s důvěryhodnosti 65 % (červená), bude strana jako celek označena červeně. Defaultně počítá MetaCheck s údaji z typu strany a čísla strany, ale toto nastavení je možné konfigurovat podle preferencí uživatele konkrétní instance MetaChecku.

<img width="766" height="790" alt="duveryhodnost" src="https://github.com/user-attachments/assets/89855471-9113-4832-84b7-b8dd411f1a87" />

## Formulář pro úpravu metadat
Prostřední sloupec obsahuje formulář pro zobrazení a úpravy automaticky vytvořených metadat pro objekt, který uživatel označí v levé části. Pro strany obsahuje formulář tato pole: PID, index (pořadí strany v předloze), číslo strany, typ strany, pozice stránky, reprezentativní strana. 

Pole, která obsahují automaticky extrahovaná metadata obsahují také ikony <img width="27" height="27" alt="i" src="https://github.com/user-attachments/assets/627cfaff-0750-4501-9eac-67a4519c1917" />, které mají barvu podle důvěryhodnosti vyčtené informace. Po najetí kurzoru na tuto ikonu se zobrazí také vyjádření důvěryhodnosti v procentech, popis pole a informace o tom, jestli je údaj vyčten automaticky nebo změněn ručně.

Automaticky vyčtená metadata lze zkontrolovat podle konkrétní strany, kde byla nalezena a je možné zobrazit jejich přesnou pozici na skenu pomocí funkce **Zobrazit v obrázku**. Při přiblížení se zoom zaměřuje automaticky na pozici, kde je konkrétní informace.

<img width="900" alt="zobrazit" src="https://github.com/user-attachments/assets/0843c0fa-8cc3-4edd-a691-5730d5060a82" />

Formulář lze zobrazit v jednodušší a složitější verzi podle preference uživatele. Také lze prohlížet metadata ve formátu XML.

## Náhled
V pravé části editační obrazovky je k dispozici náhled aktuální strany. Pokud uživatel označí vyšší metadatovou úroveň než je strana (například titul - volume), v náhledu se nic nezobrazí, protože jde o model, který nemá žádný obrázek k dispozici (mají ho jen strany). Do náhledu v pravé části je však možné připnout jakoukoliv stranu. Uživatel vybere v seznamu příslušnou stranu a tu připne (například titulní stranu, pokud potřebuje ověřit bibliografické údaje k titulu monografie) a když pak vybere v seznamu titul monografie (model volume), zůstane zobrazený náhled titulní strany.

<img width="527" height="726" alt="nahled" src="https://github.com/user-attachments/assets/c191de33-7d4a-4745-9a76-44fdee2ae304" />
