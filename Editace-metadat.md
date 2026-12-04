Obrazovka pro editování metadat je rozdělena do tří sloupců. 

<img width="900" alt="editace" src="https://github.com/user-attachments/assets/9fc4e813-dfb2-4d03-a7db-8542e0f22da5" />


V levém sloupci jsou náhledy jednotlivých stran, které lze přepnout do podoby seznamu. 

<img width="757" alt="seznam" src="https://github.com/user-attachments/assets/5b918704-62e7-4c43-b72f-dc4e3755dec3" />


### Důvěryhodnost automaticky detekovaných metadat
Strana je v náhledech či seznamu označena barvou s nejnižší hodnotou důvěryhodnosti, kterou má některý z automaticky vyčtených údajů. Pokud tedy například číslo strany je vyčteno s důvěryhodností 95 % (zelená) a typ strany s důvěryhodnosti 65 % (červená), bude strana jako celek označena červeně. Defaultně počítá MetaCheck s údaji z typu strany a čísla strany, ale toto nastavení je možné konfigurovat podle preferencí uživatele konkrétní instance MetaChecku.

<img width="597" height="525" alt="duveryhodnost" src="https://github.com/user-attachments/assets/f13a4fa8-6bc7-4bf8-9f60-11536b00a8ad" />


Prostřední sloupec obsahuje formulář pro zobrazení a úpravy automaticky vytvořených metadat pro objekt, který uživatel označí v levé části. Pro strany obsahuje formulář tato pole: PID, index (pořadí strany v předloze), číslo strany, typ strany, pozice stránky, reprezentativní strana. Levý sloupec obsahuje popis pole, ve sloupci **Originál** je uveden údaj, který byl ze skenu strany automaticky extrahován, dále je zde uvedena důvěryhodnost automaticky vyčtených dat v procentech (která je také vyjádřena barevným podbarvením řádku) a uprostřed je část, kde může uživatel data upravovat. 

<img width="666" height="498" alt="formular" src="https://github.com/user-attachments/assets/6348755c-da8b-44b4-a074-50ae0b866684" />


a v pravé části je k dispozici náhled aktuální strany. Pokud uživatel označí vyšší metadatovou úroveň než je strana, je možné do náhledu v pravé části připnout jakoukoliv stranu. Například titulní stranu, pokud uživatel potřebuje ověřit bibliografické údaje k titulu monografie (název, autor, datum vydání, nakladatel). 


