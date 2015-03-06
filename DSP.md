
# Zápočtová úloha z předmětu KIV/ZSWI

# DOKUMENT SPECIFIKACE POŽADAVKŮ

Út 5.5.15

Tým: Trained Monkeys

Členové:

Martin Graubner		graubnerm@email.cz

Markéta Wolfová		market.wolfova@gmail.com

Adam Barák		light.fire@seznam.cz

Marek Ľuptáčik		maraluptacik@gmail.com 
 



# Datové úložiště osobní elektronické zdravotní dokumentace 
# DOKUMENT SPECIFIKACE POŽADAVKŮ
## pro persistentní datové úložiště osobního EHR systému

### Verze 1.1

## Historie dokumentu

Datum	Verze	Popis	Autor

26.2.2015	1.0	Základní informace	Graubner Martin

2.3.2015	1.1	Sepsání dodaných informací	Wolfová Markéta

# 1.	Úvod
## 1.1	Předmět specifikace
Cílem projektu je vytvořit funkční systém osobní elektronické zdravotní dokumentace, tedy jednotného úložiště, kam si uživatel-pacient ukládá svá naměřená data. Těmito daty mohou být výsledky vyšetření, např. váha, tlak, EKG, ale i hodnoty naměřené aplikacemi jako jsou „sporttrackery“, krokoměry, spánkové monitory. Systém je zaměřen ryze na pacienty, nikoliv lékaře.

Tento flexibilní systém ukládání dat bude schopen v omezené míře rozeznat relevantní data a uchovat je, zároveň se vypořádat s jejich heterogenitou a automaticky se přizpůsobit jejich struktuře. Je nutné, aby veškerá data byla anotována a byl tak jasně zachován jejich význam a příslušnost ke konkrétnímu archetypu (více o archetypech dále). Pro tyto účely byla zvolena nerelační databáze ElasticSearch.

Systém bude založen na standardu openEHR. Jedná se o otevřený standard elektronické zdravotní dokumentace a je tvořen právě archetypy, které zajišťují jednoznačný popis jednotlivých medicínských domén.
Vize do budoucna tedy je, že si uživatel-pacient propojí jím využívanou aplikaci s databází (nebo data zadá ručně pomocí vytvořeného GUI), kde se z poskytnutých ověřených archetypů automaticky připraví indexy pro ukládaná data a jejich mapping. Data jsou poté uložena a připravena k případné analýze či sdílení.

## 1.2	Cílové publikum
o	tým Trained Monkeys

o	zadavatel projektu Václav Papež

o	cvičící Jan Štěbeták

o	tým Neuroinformatics Research Group

## 1.3	Rozsah projektu
Cílem naší práce bude vytvořit prototyp systému osobní elektronické zdravotní dokumentace. Jedna část práce bude načíst archetypy, rozparsovat je a přepsat relevantní části do formátu JSON zpráv. Minimální rozsah této části je zpracování archetypů typu item cluster, item tree, entry evaluation a entry observation. Zpracování zbylých typů není prioritou, ale jsou samozřejmě vítány, pokud na ně zbyde čas.

Druhá část obsahuje komunikační program pro zajištění komunikace jak s uživatelem (pomocí konzole), tak s databází (pomocí dotazů). Program umožní přidání nového archetypu a po jeho zpracování, které zajišťuje první část práce, načte danou JSON zprávu a připraví databázi na ukládání nových dat – vytvoří pro ně v databázi indexy a jejich mapping. Tento program zároveň bude plnit kontrolní činnost, tedy zajistí, že se nevytvoří duplicitní indexy podle stejného, či jen částečně pozměněného archetypu.

Třetí část projektu připadne testování a vytvoření testovací sady vstupních dat a dotazů pro ověření funkčnosti.
Tento prototyp bude po dokončení dále rozvíjen skupinou Neuroinformatics Research Group. Cílem je funkční jednoduché prostředí zaměřené na uživatele, pomoc s analýzou dat a dalším výzkumem ve zdravotnické oblasti.

Rozdělení priorit pro popis funkce systému ve třetí části dokumentu:

1)	Základní věci pro funkčnost, musí být na 100%

2)	Prioritní rozšíření systému, pokud na ně zbyde čas

3)	Další možné rozšíření, pokud bude hotové vše ostatní

## 1.4	Odkazy
MOUČEK, R., PAPEŽ, V., Archetypes Development in Electrophysiology Domain, dostupné na WWW: http://www.scitepress.org/DigitalLibrary/Link.aspx?doi=10.5220/0005282806110616.

JEŽEK, P., MOUČEK, R. System for EEG/ERP Data and Metadata Storage and Management. Neural Network World, 2012, roč. 22, č. 3, s. 277-290. ISSN: 1210-0552

 
# 2.	Obecný popis
## 2.1	Kontext systému
Jedná se o nově vznikající systém navazující na myšlenku EEG/ERP portálu, který již byl úspěšně realizován. Jedná se o portál určený primárně k sepisování oborových zkušeností a uchovávání dat z experimentů a měření. Využívá relační databázi, která není natolik přístupná změnám jako nerelační verze a je tedy určena jen pro konkrétní, předem určený typ dat.

Postupem času ovšem vzrostla potřeba uchovávat další typy dat, vytvářet pro ně nové indexy a omezení a tyto data analyzovat, proto námi vyvíjený systém bude využívat databázi nerelační, konkrétně ElasticSearch.

## 2.2	Funkce produktu
o	Načtení archetypu, rozbor textu a přepis na JSON zprávy

o	Kontrola duplicity, změn apod. programem pro komunikaci s databází

o	Pokud indexy pro daný archetyp v databázi ještě neexistují, vytvoření indexů a jejich mappingu

## 2.3	Třídy uživatelů
Prototyp, který je cílem této práce, je určen pro skupinu vývojářů, tedy lidí, kteří mají potřebné technické a oborové znalosti na to, aby na produktu v rámci dalšího vývoje pracovali.

Cílový produkt předpokládá tři hlavní skupiny uživatelů:

o	Zdraví dospělí: lidé, kteří se zajímají o své zdraví a životosprávu, budou produkt využívat ke každodenní či občasné analýze jejich zdravotní kondice. Motivací jim bude zlepšení kvality života a dlouhodobá prevence nemocí.

o	Senioři: starší lidé, kteří již mají nějaké zdravotní problémy a potřebují jednoduchý systém, který jim pomůže každodenně sledovat a analyzovat jejich zdravotní stav a sdílet tyto výsledky s jejich lékařem. Motivací jim bude možnost okamžité kontroly zdravotního stavu, konzultace s lékařem a tím předpokládané zlepšení kvality života.

o	Sportovci: aktivní lidé, kteří mají zájem o měření a analýzu svých výkonů při sportu, zajímají se o svou životosprávu a správný jídelníček. Motivací jim bude zlepšení výkonů a udržování kondice.

## 2.4	Provozní prostředí
Systém poběží na stolním počítači (jakém) a bude optimalizován pro operační systémy Windows (verze) a Linux. 
Databáze pro účely našeho prototypu poběží na virtuálním stroji.

Nutná je spolupráce s databází ElasticSearch.

## 2.5	Omezení návrhu a implementace
o	Programovací jazyk: Java

o	Formáty dat: archetypy jsou ve formátu ADL a zprávy pro ElasticSearch v JSON formátu

o	Archetypy: budeme pracovat s již existujícími archetypy, nebudeme vytvářet nové

o	Ukládání dat: nerelační databáze ElasticSearch a její API

## 2.6	Uživatelská dokumentace 
Uživatelská dokumentace bude zapisována jako WIKI stránka v systému pro správu projektu GitHub a před odevzdáním finální verze projektu transportována do PDF formátu. Bude obsahovat návod k obsluze a příklady na vzorových datech.


# 3.	Funkce systému
## 3.1	Převedení archetypu na JSON zprávy
### 3.1.1	Popis a priorita
Výstupem bude program, který dokáže vstupní archetyp zadaného typu (item cluster, item tree, entry evaluation a entry observation) převést z formátu ADL na formát JSON. Tato funkce má prioritu číslo 1, tedy nejvyšší.
### 3.1.2	Události a odpovědi
Program přečte zadaný vstupní dokument, text zpracuje a vytvoří soubor formátu JSON se stejným názvem. Komunikace s uživatelem není nutná, jelikož ji bude v budoucnu zajišťovat komunikační program vyvíjený v druhé části práce.
### 3.1.3	Funkční požadavky
POŽADAVEK-1: reakce na jméno vstupního souboru, při správném vstupu podat komunikačnímu programu hlášení o správném průběhu, v případě chyby podat hlášení o chybě a program ukončit.

## 3.2	Načtení  JSON zpráv
### 3.2.1	Popis a priorita
Komunikační program načte výsledný JSON dokument. Tato funkce má prioritu číslo 1, tedy nejvyšší.
### 3.2.2	Události a odpovědi
Program po správném proběhnutí konverzního programu z první části načte výsledný dokument (stejného jména s příponou .json). 
### 3.2.3	Funkční požadavky
POŽADAVEK-2: reakce na správný průběh konverzního programu načtením výstupního souboru.

## 3.3	Kontrola JSON zpráv
### 3.3.1	Popis a priorita
Program zkontroluje, zda načtený JSON dokument neobsahuje již zpracovaný archetyp. V případě, že ano, ještě se přesvědčí, že neobsahuje změny. Tato funkce má prioritu číslo 2, tedy střední.
### 3.3.2	Události a odpovědi
Kontrola bude zajištěna dotazem na databázi, zda indexy pro archetyp s daným ID již nejsou vytvořené. Pokud ne, přichází na řadu další funkce programu, 3.4 Komunikace s ElasticSearch. Pokud ano, program zjistí, zda nebyl archetyp změněn. Pokud ne, přesune se na funkci 3.5 Komunikace s uživatelem a vypíše hlášení. Pokud ano, proběhne aktualizace databáze opět dle funkce 3.4 Komunikace s ElasticSearch.
### 3.3.3	Funkční požadavky
POŽADAVEK-3: program se dotáže databáze, zda dané ID již existuje.

POŽADAVEK-4: pokud ID neexistuje, program pokračuje na 3.4 Komunikace s ElasticSearch (vytvoření indexů).

POŽADAVEK-6: pokud ID existuje, program zjišťuje, zda byl archetyp změněn.

POŽADAVEK-7: pokud archetyp nebyl změněn, program pokračuje na 3.5 Komunikace s uživatelem (výpis hlášky).

POŽADAVEK-8: pokud archetyp byl změněn, program pokračuje na 3.4 Komunikace s ElasticSearch (aktualizace indexů v databázi).

## 3.4	Komunikace s ElasticSearch
### 3.4.1	Popis a priorita
Program zajišťuje veškerou komunikaci (tvoření indexů, mapping, dotazování) s databází. Tato funkce má prioritu číslo 1, tedy nejvyšší.
### 3.4.2	Události a odpovědi
Pokud program kontrolou zjistí, že zadaný archetyp ještě neexistuje v databázi, pomocí JSON zpráv vytvoří indexy pro ukládání dat. Pokud daný archetyp již v databází existuje, program zajistí aktualizaci databáze.
### 3.4.3	Funkční požadavky
POŽADAVEK-9: při neexistenci daného archetypu v databázi vytvoření indexů a mappingu

POŽADAVEK-10: při existenci archetypu, který byl poté pozměněn aktualizace databáze

## 3.5	Komunikace s uživatelem
### 3.5.1	Popis a priorita
Program bude pomocí konzole komunikovat s uživatelem, tedy přijímat vstupy a vypisovat důležité zprávy o běhu operace. Tato funkce má prioritu číslo 1, tedy nejvyšší.
### 3.5.2	Události a odpovědi
Program umožní uživateli zadat jméno vstupního archetypu. V případě chybného běhu konverzního programu vypíše chybovou hlášku a umožní uživateli vstup opravit. Pokud databáze již obsahuje archetyp zadaný uživatelem, který od té doby nebyl změněn, vypíše tuto skutečnost na konzoli a umožní uživateli zadat jiný název archetypu.
### 3.5.3	Funkční požadavky
POŽADAVEK-11: program v případě chybného běhu konverzního programu vypíše chybovou hlášku a umožní uživateli vstup opravit.

POŽADAVEK-12: pokud databáze již obsahuje daný archetyp, který od té doby nebyl změněn, vypíše tuto skutečnost na konzoli a umožní uživateli zadat jiný název archetypu.

## 3.6	Převedení dalších typů archetypů na JSON zprávy
### 3.6.1	Popis a priorita
Konverzní program dokáže zpracovat další typ vstupního archetypu a převést jej z formátu ADL na formát JSON. Tato funkce má prioritu číslo 3, tedy nejnižší.
### 3.6.2	Události a odpovědi
Program přečte zadaný vstupní dokument, text zpracuje a vytvoří soubor formátu JSON se stejným názvem. Komunikace s uživatelem není nutná, jelikož ji bude v budoucnu zajišťovat komunikační program vyvíjený v druhé části práce.
### 3.6.3	Funkční požadavky
POŽADAVEK-13: reakce na jméno vstupního souboru, při správném vstupu podat komunikačnímu programu hlášení o správném průběhu, v případě chyby podat hlášení o chybě a program ukončit.


# 4.	Požadavky na vnější rozhraní
## 4.1	Uživatelská rozhraní
Uživatelské rozhraní bude realizováno formou konzole, GUI není předmětem této práce a nebude tedy vyžadováno.

## 4.2	Softwarová rozhraní
Vyvíjený systém se bude skládat ze dvou částí. První část bude pracovat s openEHR a archetypy – načítat je, parsovat a přepisovat na JSON zprávy. V druhé části bude výsledný JSON dokument načten programem, který bude mít za úkol zkontrolovat, zda v databázi už daný archetyp není zaznamenán a pokud ano, zda mezitím došlo k nějakým změnám. Tento program bude také komunikovat s uživatelem (pomocí konzole) a s databází – načtenými JSON zprávami vytvořit indexy pro nová data a řešit dotazování na data.

Tyto části na sobě budou v průběhu vývoje nezávislé a poté se propojí pomocí nadstavby, která je bude používat ve formě knihoven.


# Dodatek A: Slovníček

EHR (Electronic Health Record): elektronická zdravotní dokumentace

JSON (JavaScript Object Notation): datový formát pro výměnu dat


# Prohlášení zadavatele: 
Předkládaný dokument specifikace požadavků verze 1.1 vytvořený týmem Trained Monkeys jsem detailně přečetl a potvrzuji, že popisuje naši nejlepší současnou představu o požadavcích na software.  Souhlasím s tím, že všechny případné budoucí změny budu provádět podle předem stanoveného procesu, na kterém jsem se s týmem Trained Monkeys dohodl.

V Plzni dne 5.3.2015				Václav Papež

								…………………………………………………
									Podpis zadavatele

Prohlášení týmu:
Tým Trained Monkeys se zavazuje vytvořit a předat sw produkt specifikovaný v tomto dokumentu zadavateli v dohodnutém rozsahu, kvalitě a termínu, nejdéle však do DD.MM.YYYY.

V Plzni dne 5.3.2015				Martin Graubner

								…………………………………………………
									Podpis šéfa týmu
