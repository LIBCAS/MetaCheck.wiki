Záložka Importy umožňuje uživateli nahrát data pro zpracování v nástroji Metakat a následně je upravit a uložit.

<img width="1890" height="882" alt="import" src="https://github.com/user-attachments/assets/2e752847-4386-41d2-9bf5-98873631c1ec" />

Uživatel vybere složku, v níž jsou data, která chce zpracovat. Poté vybere model, který chce použít:
* **chapter**– zpracování metadat titulu monografie, kapitol monografie a jednotlivých stran (_Získává bibliografické údaje o knihách a obsah propojený se stranami kapitol. Zároveň rozpoznává čísla a typy stran a odděluje jednotlivé knihy či díly v dávce. Použijte pro jednu samostatnou knihu, několik vzájemně nesouvisejících samostatných knih nebo díly jednoho vícedílného díla. Zachovejte pořadí snímků. Nekombinujte samostatné knihy s díly vícedílného díla, různá vícedílná díla ani knihy s časopisy či novinami. Obsah zpracovává samostatně pro každou knihu či díl. Není určen pro časopisecké obsahy článků a recenzí ani pro získávání údajů o jednotlivých článcích. Zpracování nevyužívá externí službu AI a není spojeno s poplatky za její použití._)
* **monograph**– zpracování metadat titulu monografie a jednotlivých stran (_Rozpoznává čísla a typy stran, odděluje knihy či díly v dávce a získává bibliografické údaje, například název, autory a údaje o vydání. Použijte pro jednu samostatnou knihu, několik vzájemně nesouvisejících samostatných knih nebo díly jednoho vícedílného díla. Zachovejte pořadí snímků. Nekombinujte samostatné knihy s díly vícedílného díla, různá vícedílná díla ani knihy s časopisy či novinami. Nezpracovává obsahy ani kapitoly. Zpracování nevyužívá externí službu AI a není spojeno s poplatky za její použití._)
* **periodical**– zpracování metadat titulu periodika, ročníku, čísel a jednotlivých stran (_Rozpoznává čísla a typy stran, odděluje jednotlivá čísla periodika a získává jejich bibliografické údaje. Seskupuje čísla do ročníků pod společný titul periodika. Použijte pro po sobě následující čísla nebo ročníky jednoho časopisu, novin či jiného periodika. Zachovejte pořadí snímků a čísla každého ročníku ponechte pohromadě. Nekombinujte různé tituly periodik ani nepřidávejte knihy. Nezpracovává obsahy ani kapitoly. Zpracování nevyužívá externí službu AI a není spojeno s poplatky za její použití._)

Kliknutím na tlačítko
<img width="147" height="62" alt="zpracovat" src="https://github.com/user-attachments/assets/5d8599f4-7150-498d-bfd9-4a2597f92d07" />
jsou vybraná data odeslána ke zpracování přes API Metakatu a dále je možné dávku sledovat v záložce „Dávky“.

