Obrazovka pro editování metadat je rozdělena do tří sloupců. 

<img width="900" alt="editace" src="https://github.com/user-attachments/assets/9fc4e813-dfb2-4d03-a7db-8542e0f22da5" />


V levém sloupci jsou náhledy jednotlivých stran, které lze přepnout do podoby seznamu. 

<img width="757" alt="seznam" src="https://github.com/user-attachments/assets/5b918704-62e7-4c43-b72f-dc4e3755dec3" />


### Důvěryhodnost automaticky detekovaných metadat
Strana je v náhledech či seznamu označena barvou s nejnižší hodnotou důvěryhodnosti, kterou má některý z automaticky vyčtených údajů. Pokud tedy například číslo strany je vyčteno s důvěryhodností 95 % (zelená) a typ strany s důvěryhodnosti 65 % (červená), bude strana jako celek označena červeně. Defaultně počítá MetaCheck s údaji z typu strany a čísla strany, ale toto nastavení je možné konfigurovat podle preferencí uživatele konkrétní instance MetaChecku.

<img width="597" height="525" alt="duveryhodnost" src="https://github.com/user-attachments/assets/f13a4fa8-6bc7-4bf8-9f60-11536b00a8ad" />


Prostřední sloupec obsahuje formulář pro zobrazení a úpravy automaticky vytvořených metadat pro objekt, který uživatel označí v levé části. Pro strany obsahuje formulář tato pole: PID, index (pořadí strany v předloze), číslo strany, typ strany, pozice stránky, reprezentativní strana. Formulář obsahuje popis pole, ve sloupci **Originál** je uveden údaj, který byl ze skenu strany automaticky extrahován, dále je zde uvedena důvěryhodnost automaticky vyčtených dat v procentech (a barevným podbarvením řádku) a uprostřed je část, kde může uživatel data upravovat nebo úplně smazat, aby konkrétní pole zůstalo prázdné. 

<img width="666" height="498" alt="formular" src="https://github.com/user-attachments/assets/6348755c-da8b-44b4-a074-50ae0b866684" />


V pravé části editační obrazovky je k dispozici náhled aktuální strany. Pokud uživatel označí vyšší metadatovou úroveň než je strana (například titul - volume), v náhledu se nic nezobrazí, protože jde o model, který nemá žádný obrázek k dispozici (mají ho jen strany). Do náhledu v pravé části je však možné připnout jakoukoliv stranu. Uživatel vybere v seznamu příslušnou stranu a tu připne (například titulní stranu, pokud potřebuje ověřit bibliografické údaje k titulu monografie) a když pak vybere v seznamu titul monografie (model volume), zůstane zobrazený náhled titulní strany.


<img width="631" height="153" alt="nahled" src="https://github.com/user-attachments/assets/fd7f5696-3bb9-4d3f-8c3f-82636950fba2" />

