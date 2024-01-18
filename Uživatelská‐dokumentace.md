# Databáze mrtvých webových zdrojů - Uživatelská příručka

**Databáze mrtvých webových zdrojů** je specializovanou veřejnou databází, která zobrazuje ve strukturované formě údaje získané prostřednictvím aplikace Extinct Websites. Jejím cílem je podat zprávu o zanikajícím webovém obsahu prostřednictvím statistik, z nichž si bude možné udělat představu o trendech v průběhu času. Vzhledem k proměnlivé povaze webu (webové stránky zanikají, obnovují svou činnost, svůj obsah mění nebo přesouvají na jinou adresu, mohou mít krátkodobý výpadek nebo na nich probíhá technická údržba) nelze žádný zdroj definitivně označit za mrtvý. Databáze zahrnuje zdroje vyhodnocené jako zaniklé v době kontroly. Může proto zahrnovat i weby, které jsou „živé“.

Databáze obsahuje několik parametrů, které vychází z API naší aplikace Extinct websites. Níže je vypsán seznam:

- URL - seznam URL adres zdrojů prolinkovaných na archivní kopie Webarchivu
- Datum zjištěného úmrtí - datum, kdy jsme zjistili úhyn webového zdroje
- Stavový kód - poslední zjištěný HTTPS kód
- Datum, od kterého webový zdroj evidujeme
- Index mrtvosti - index, kterým vyhodnocujeme ohrožení zdroje, který se skládá z několika parametrů (metadata stránek, obsah stránek, informace z whois databáze). Pokud se objevuje „křížek“, index mrtvosti se nepodařilo vypočítat z důvodu nedostatku dat.

**Kontroly lze nastavit dle potřeb kurátora, rychlost kontrol je ovlivněna technickými podmínkami, jako je výkon serveru a vytížení sítě.**


***

![Snímek obrazovky 2023-11-30 v 14 25 51](https://github.com/WebarchivCZ/databaze-mrtvych-webovych-zdroju/assets/62152053/9f0e97e1-4b60-4a97-9dff-3291203a34c7)
_Obr.1 Hlavním ukazatelem je graf umožňující zobrazit úhyn webů v čase. Dále zobrazujeme jako důležitý údaj počet dosavadně identifikovaných mrtvých webů a procentuální vyjádření z celkového počtu sledovaných webových stránek._

***

![Snímek obrazovky 2023-11-30 v 14 26 19](https://github.com/WebarchivCZ/databaze-mrtvych-webovych-zdroju/assets/62152053/29f309e9-3c68-4c0b-9497-69ef269ae66b)
_Obr.2 Dále zobrazujeme uživateli dvě hlavní tabulky – seznam mrtvých webů celkově, jenž lze stáhnout ve formátu CSV plus seznam všech trackovatelných webů (Obr.3), taktéž dostupný ke stažení k CSV/ XLSX. Totéž se bude po dosažení ročního limitu tvořit jako souhrnná statistika/zpráva pro jednotlivé minulé roky. (Obr.4.)_

***

![Snímek obrazovky 2023-11-30 v 14 26 44](https://github.com/WebarchivCZ/databaze-mrtvych-webovych-zdroju/assets/62152053/4ef84651-a670-4224-adcf-b0888ac57255)
_Obr.3_

***

![Snímek obrazovky 2023-11-30 v 14 24 25](https://github.com/WebarchivCZ/databaze-mrtvych-webovych-zdroju/assets/62152053/74e73f78-2208-4c91-84d3-5be437a5532c)

_Obr. 4 Uzavřená zpráva za daný uplynulý rok._



