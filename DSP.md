
# Zápočtová úloha z předmětu KIV/ZSWI

# DOKUMENT SPECIFIKACE POŽADAVKŮ

Út 12.5.15

Tým: Trained Monkeys

Členové:
Martin Graubner		graubnerm@email.cz
Markéta Wolfová		market.wolfova@gmail.com
Adam Barák		light.fire@seznam.cz
Marek Ľuptáčik		maraluptacik@gmail.com 
 

[Toto je titulní stránka určená pro reálné projekty. Nápovědu v modré barvě prosím nahraďte skutečným textem.]

# Datové úložiště osobní elektronické zdravotní dokumentace 
# DOKUMENT SPECIFIKACE POŽADAVKŮ
## pro <podsystém nebo vlastnost>

### Verze 1.0

## Historie dokumentu

Datum	Verze	Popis	Autor
26.2.2015	1.0	Základní informace	Graubner Martin

# 1.	Úvod
## 1.1	Předmět specifikace
Popište softwarový produkt, jehož požadavky se tato specifikace zabývá. Uveďte číslo verze. Pokud se specifikace týká jen části systému, tuto část zřetelně vymezte.
## 1.2	Typografické konvence, 
Popište textové styly, způsob vyznačování nebo důležitější notace. Uveďte například, jestli se priorita obecných požadavků vztahuje i na všechny odvozené podrobné požadavky, nebo jestli má mít každý funkční požadavek svou vlastní prioritu.
## 1.3	Cílové publikum, návod ke čtení
Uveďte seznam čtenářů, pro které je specifikace určena. Popište rozdělení zbytku specifikace.
## 1.4	Rozsah projektu
Stručně popište specifikovaný software a jeho účel. Popište vztah systému k firemním cílům, podnikatelským strategiím. Jestliže máte vizi a rozsah projektu popsané jiným dokumentem, pouze se na něj odkažte. Pokud se jedná o specifikaci další verze inkrementálně vyvíjeného systému, popište také konkrétní rozsah této verze (podmnožiny dlouhodobé strategické vize dokumentu).
## 1.5	Odkazy
Zde uveďte úplný seznam dokumentů citovaných nebo odkazovaných v tomto DSP. Anotace všech dokumentů by měla být ve standardním formátu. Jedna možnost: Autoři (pokud jsou v dokumentu uvedeni), název, datum vydání a vydavatel. Pokud to není zřejmé, je třeba také uvést, odkud lze dokument získat (nejlépe URL). Pokud je odkazů velké množství, lze je uvést v příloze.
 
# 2.	Obecný popis
## 2.1	Kontext systému
Popište původ systému a jeho kontext.  Například jestli jde o dalšího člena rodiny produktů, náhradu existující aplikace, či úplně nový produkt. Pokud specifikace popisuje komponentu většího systému, jak tato komponenta do celkového systému zapadá. Nakreslete jednoduchý diagram znárodňující hlavní komponenty systému, vztahy mezi podsystémy a externí rozhraní.
## 2.2	Funkce produktu
Popište hlavní funkce softwarového produktu (stačí obecný přehled např. „příprava a tisk faktur“). Uveďte funkce tak, aby jejich soupis byl přehledný pro každého čtenáře dokumentu. Připojte obrázek hlavních skupin požadavků a vztahů mezi nimi (diagram datových toků, diagram případů užití, diagram tříd).
## 2.3	Třídy uživatelů
Popište třídy uživatelů, které budou produkt používat, a jejich hlavní vlastnosti.
## 2.4	Provozní prostředí
Popište prostředí, ve kterém systém poběží – včetně hardwaru, typu a verze operačního systému, zeměpisného umístění uživatelů, serverů a databází. Uveďte seznam všech softwarových komponent a systémů, se kterými musí systém spolupracovat.
## 2.5	Omezení návrhu a implementace
Popište libovolné faktory, které omezují možnosti vývojářů, a důvody těchto omezení (konkrétní technologie, programovací jazyky, typy webových prohlížečů, formáty pro výměnu dat apod.)
## 2.6	Uživatelská dokumentace 
Uveďte seznam všech součástí uživatelské dokumentace, která se bude se systémem dodávat (uživatelské manuály, online nápověda, průvodci, atd.)
## 2.7	Předpoklady a závislosti
Uveďte všechny známé předpoklady, které mohou ovlivnit požadavky v tomto dokumentu (např. plánované komponenty získané od jiných dodavatelů). Pokud jsou tyto předpoklady nepravdivé (nesdílené, či mění se), dojde k problémům, některé předpoklady mohou být pro projekt rizikové. Popište také všechny závislosti projektu na vnějších okolnostech, na které nemáte přímý vliv.
# 3.	Funkce systému
Tato šablona je uspořádána podle funkcí sytému, funkční požadavky však můžete třídit i jiným způsobem. Popis funkčních požadavků bude tvořit většinu DSP. Požadavky specifikujte tak podrobně, aby jejich popis postačoval jak pro návrh systému, tak pro otestování systému na shodu s požadavkem.

## 3.1	Funkce systému 1
Popište funkci systému několika slovy (např. 3.1 Kontrola překlepů).
### 3.1.1	Popis a priorita
	Napište krátký popis funkce a zařaďte ji do skupiny s vysokou, střední, nebo nízkou prioritou.
### 3.1.2	Události a odpovědi
	Uveďte seznam událostí (např. uživatelských akcí nebo signálů z vnějších zařízení) a odpovídajícího chování systému.
### 3.1.3	Funkční požadavky
	Popište podrobně všechny funkční požadavky spojené příslušnou  funkcí. Nezapomeňte popsat reakce systému na očekávané chybové stavy nebo chybové akce a vstupy. Každý funkční požadavek označte jedinečným identifikátorem.
POŽADAVEK-1:	
POŽADAVEK-2:	
## 3.2	Funkce systému 2 (atd.)
# 4.	Požadavky na vnější rozhraní
## 4.1	Uživatelská rozhraní
Popište logické vlastnosti každého z uživatelských rozhraní, které systém potřebuje (např. odkazy na GUI standardy; standardy týkající se fontů, obrázků, ovládacích prvků; možnosti rozlišení obrazovky, standardní tlačítka, která se mají objevit na každé obrazovce; klávesové zkratky; pravidla pro zobrazení zpráv; pravidla ohledně lokalizace softwaru; pomůcky pro postižené apod.)
## 4.2	Hardwarová rozhraní
Popište vlastnosti každého hardwarového rozhraní mezi softwarovými a hardwarovými komponentami systému (např. seznam podporovaných zařízení, datová a řídící rozhraní, použité komunikační protokoly apod.)
## 4.3	Softwarová rozhraní
Popište rozhraní mezi vyvíjeným softwarem a konkrétními verzemi dalších softwarových komponent, například databází, OS, knihoven, integrovaných komponent, ad. Popište princip komunikace, zprávy, data a řídící signály, které si systém s těmito komponentami vyměňuje. Popište sdílená data. Uveďte služby, na kterých závisí externí softwarové komponenty.
## 4.4	Komunikační rozhraní
Popište požadavky na všechny komunikační funkce, které bude systém používat (e-mail, webový prohlížeč, protokoly, elektronické formuláře, ad.). Popište formát pro výměnu zpráv, zabezpečení komunikačních kanálů, šifrování, přenosové rychlosti, synchronizační mechanismy.
# 5.	Další parametrické (mimofunkční) požadavky
## 5.1	Výkonnostní požadavky
Uveďte konkrétní požadavky na výkon jednotlivých funkcí systému a vysvětlete důvody, které k nim vedly. Buďte co nejpřesnější (např. „na jednouživatelském PC s procesorem Intel Pentium Core 2 Duo o taktovací frekvenci 3,16 GHz a OS Windows XP s alespoň 60% volných systémových prostředků bude 95% databázových dotazů do registru vyřízeno do dvou sekund) 
## 5.2	Bezpečnostní požadavky
Popište požadavky, které se zabývají možnými ztrátami, škodami anebo zraněními, k nimž by používáním systému mohlo dojít. Uveďte všechna bezpečnostní opatření nebo akce, jež je třeba provést, a všechny potenciálně nebezpečné akce, kterým je třeba zabránit. Uveďte seznam bezpečnostních certifikací, předpisů a nařízení, kterým musí systém odpovídat. (příklad bezpečnostního požadavku:“ pokud teplota přesáhne 80 C, systém spustí záložní chlazení“).
Popište všechny požadavky na bezpečnost, integritu, a důvěrnost přístupu k systému datům, která systém zpracovává nebo vytváří (např.: „každý uživatel si hned po přihlášení musí změnit heslo“). 
## 5.3	Kvalitativní parametry
Popište jakékoli kvalitativní požadavky, na kterých zákazníkům záleží. Požadavky musí být konkrétní, měřitelné a ověřitelné. Všechny parametry rozdělte podle priority.
•	požadavky na snadnost používání -  např. doba potřebná pro zaškolení obyčejného uživatele, doba trvání konkrétní úlohy apod.
•	požadavky na spolehlivost - průměrná doba mezi haváriemi apod.)
•	požadavky na robustnost (doba opravy po havárii apod.
•	požadavky na udržovatelnost - snadnosti údržby systému po jeho uvedení do provozu. – např. programátorská konvence (odsazování, způsob pojmenování tříd a metod), programy pro údržbu, verzování apod.
# 6.	Ostatní požadavky
Popište libovolné další požadavky, na které v ostatních částech specifikace nezbylo místo, např. právní požadavky, požadavky na lokalizaci, provoz, správa a údržba systému,…
Dodatek A: Slovníček
Zde uveďte a vysvětlete všechny termíny, zkratky atd., které jsou zapotřebí pro správnou interpretaci DSP.
Dodatek B: Analytické modely
Zde dle okolností uveďte nebo odkazujte na související analytické modely (diagramy datových toků, diagramy tříd, ERA digramy ad.)
Dodatek C: Seznam úkolů
Tato část slouží jako průběžně aktualizovaný seznam otevřených požadavků, které se musí dokončit. V požadavcích mohou chybět informace, čeká se na rozhodnutí, na prověření funkcionality komponenty třetí strany ad. 

# Prohlášení zadavatele: 
Předkládaný dokument specifikace požadavků verze [Nahraďte číslem verze] vytvořený týmem Trained Monkeys jsem detailně přečetl a potvrzuji, že popisuje naši nejlepší současnou představu o požadavcích na software.  Souhlasím s tím, že všechny případné budoucí změny budu provádět podle předem stanoveného procesu, na kterém jsem se s týmem Trained Monkeys dohodl.

V Plzni dne 5.3.2015					[Nahraďte jménem zadavatele]
								…………………………………………………
									Podpis zadavatele

Prohlášení týmu:
Tým Trained Monkeys se zavazuje vytvořit a předat sw produkt specifikovaný v tomto dokumentu zadavateli v dohodnutém rozsahu, kvalitě a termínu, nejdéle však do DD.MM.YYYY.

V Plzni dne 5.3.2015				Martin Graubner
								…………………………………………………
									Podpis šéfa týmu

