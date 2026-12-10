Uživatel v ProArcu vybere importní profil MetaCheck Import a u položky MetaKat vybere model podle toho, jaký dokument bude zpracovávat (monografie, periodikum). Popis modelů je k dispozici [[zde|Import dávky přímo do Metachecku]]. V připojeném adresáři vybere příslušný dokument a poté v dialogovém okně záznam z ProArcu, k němuž se následně zpracovaná dávka připojí. 

<img width="900" alt="importproarc" src="https://github.com/user-attachments/assets/00a0efb9-e5a4-47b2-8853-1509d27d3180" />


Tím je dávka prostřednictvím API Metakatu odeslána ke zpracování. Uživatel do ProArcu importuje sken ve formátu TIFF, OCR ve formátu txt a alto.xml soubor, vše pro každou naskenovanou stranu. Do Metakatu ProArc posílá skeny ve formátu JPEG, které předtím vygeneruje. Jsou menší než původní soubory ve formátu TIFF, ale mají stejné rozměry, jsou proto pro posílání mezi různými nástroji vhodnější. 

Metakat vyčte data a vytvoří soubory v upraveném formátu [MODS](https://www.loc.gov/standards/mods/). Do formátu MODS byly pro účely komunikace mezi oběma nástroji vloženy nové elementy pro zápis jistoty vyčtených metadat a všech procesů, kterými objekty procházejí (upravený formát MODS je podrobněji popsán [zde](https://github.com/DCGM/MetaKat/wiki/Output-formats). Vztahy mezi záznamy (například, že konkrétní strany patří do konkrétní kapitoly apod.) jsou vyjádřeny ve formátu [JSON](https://www.json.org/json-cz.html). 
Když je dávka načtena, změní se status dávky a uživatel se může přepnout do rozhraní MetaCheck, kde je možné prohlížet a také upravovat všechna vyčtená metadata.
