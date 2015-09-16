


# Inneh�ll 


* Inneh�ll 
* Introduktion 
 * F�rkortningar och termer 
 * Bakgrund 
 * Syfte 
 * Referenser 
  * Allm�nt 
  * Yttre arkitektur 
  * Inre arkitektur 
* Sammanfattning 
* Den yttre arkitekturen 
 * Orkestrerande integrationstj�nster 
 * Atom�ra integrationstj�nster 
  * Synkrona, atom�ra tj�nster 
  * Asynkrona, atom�ra tj�nster 
 * Exempel 
* Den inre arkitekturen 
 * Verksamhetskomponenter 
  * Processkomponent 
  * Entitetskomponent 
  * Adapterkomponent 
  * Plattformskomponent 
 * Exempel 
* Samverkan yttre och inre arkitektur 
* Exempel profil 

# Introduktion 

## F�rkortningar och termer  

|| *F�rkortning* || *Betydelse* ||
|| VGR || V�stra G�talandsregionen ||
|| SSL || Stockholms L�ns Landsting ||
|| 3R || Samarbete mellan tre regioner; VGR, Region Sk�ne och SLL ||
|| RIV || Regelverk f�r interoperabilitet i v�rden ||
||�BIF || Bastj�nster f�r informationsf�rs�rjning ||
|| MIM || Meddelandeinformationsmodell, begrepp fr�n RIV ||
|| OSOA || Open Service Oriented Architecture - Organisationen bakom bland annat SCA ||
|| SCA || Service Component Architecture ||
|| SKL || Sveriges Kommuner och Landsting ||


## Bakgrund 
H�r beskrivs den logiska delen av den referensarkitektur som har tagits fram gemensamt inom 3R och sl�ppts som �ppen k�llkod av VGR h�r under �ppna program. 

Referensarkitekturen innefattar �ven en mer konkret och implementationsn�ra teknisk arkitektur, se  [ Teknisk_arkitektur ]  ( Teknisk_arkitektur ) .

## Syfte 

Den logiska referensarkitekturens viktigaste inneh�ll �r dess metamodeller, s� kallade _referensmodeller_. Dessa definierar det vokabul�r som skall anv�ndas n�r man talar om arkitektur, och svarar p� fr�gor som "Vad menar vi med ett _system_ och hur f�rh�ller det sig till en _komponent_?" etc.

Alla IT-l�sningar som upphandlas och utvecklas skall baseras p� dessa referensmodeller. Syftet med den logiska arkitekturen och referensmodellerna �r allts� att definiera den taxonomi som till�mpas b�de internt och i kommunikationen med leverant�rer samt den struktur som f�rv�ntas av de l�sningar som byggs eller upphandlas.

Se �ven  [ Introduktion_till_RA ]  ( Introduktion_till_RA )  f�r �vergripande syfte med att ha en referensarkitektur. 

## Referenser 
### Allm�nt 
|| *Organisation* || *Dokument* || *Beskrivning* ||
|| 3R || [Modell_Referensarkitektur_oppna_program.EAP](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Logisk_arkitektur/Modell_Referensarkitektur_oppna_program.EAP ) || Modell f�r referensarkitektur. Formatet �r specifikt f�r produkten Enterprise Architect. Produktsida: http://www.sparxsystems.com.au/products/. Gratis "Viewer" kan laddas ner h�r: http://www.sparxsystems.com.au/bin/EALite.exe ||

### Yttre arkitektur 

|| *Organisation* || *Dokument* || *Beskrivning* ||
|| Carelink || [ VIT-bokens tekniska arkitektur](http://www.carelink.se/utvecklingsarbete/sakerhet/nationell_arkitektur/vit-bokens_tekniska_arkit/ ) || VIT-bokens tekniska arkitektur (T-boken) �r en �vergripande teknisk anvisning framtagen av sjukv�rdsr�dgivningen/Carelink p� uppdrag av SKLs arkitekturledning. T-boken �r i sin tur en del i en �vergripande arkitektur som t�cker perspektiven Verksamhet, Information och Teknik - den s.k. VIT-boken. T-boken inneh�ller bl a en referensarkitektur som den yttre arkitekturen �r baserad p�. ||

### Inre arkitektur 

|| *Organisation* || *Dokument* || *Beskrivning* ||
|| OSOA || [SCA](http://www.osoa.org/display/Main/Service+Component+Architecture+Home ) || Inneh�ller ett antal specifikationer kring SCA. ||

Se  [ Introduktion_till_RA ]  ( Introduktion_till_RA )  f�r l�nkar till �vriga dokument inom referensarktekturen.

# Sammanfattning 
Den logiska referensarkitekturen �r uppdelad i en inre och en yttre arkitektur. Arkitekturen �r formaliserad med hj�lp av referensmodeller, ett slags metamodeller som beskriver termer/entiteter samt hur dessa relaterar till varandra. 

Referensmodellerna best�r av tv� delar: en referensmodell f�r den _inre_ arkitekturen och en referensmodell f�r den _yttre_ arkitekturen.

Den inre arkitekturen beskriver principer f�r arkitekturen inom de _system_ som utvecklas eller upphandlas. Varje system modulariseras genom att delas upp i ett antal _verksamhetskomponenter_. Den inre arkitekturen bygger p� principerna f�r SCA. 

Den yttre arkiteturen beskriver hur systemen integreras med varandra genom en tj�nsteorienterad arkitektur. Referensmodellen f�r den yttre arkitekturen definierar _integrationstj�nster_, vilket �r de tj�nster som kr�vs f�r integration av verksamhetens processer. Integrationstj�nsterna �r indelade i olika _tj�nstedom�ner_. 

Kopplingen mellan den inre och den yttre arkitekturen utg�rs av att en tj�nstedom�n, i idealfallet, �r lika med ett system. Det �r _verksamhetskomponenterna_ som publicerar de integrationstj�nster som beh�vs f�r att systemet ska kunna integreras med andra system. 


Yttre arkiteturer - dvs specifikationer av integrationstj�nster - drivs fram och �gs av en _Enterprise Architecture_-funktion. Inre arkitektur � de verksamhetskomponenter som sammantaget realiserar best�lld funktionalitet inom ramen f�r en tj�nstedom�n/ett system � bildar ett frist�ende f�rvaltningsobjekt. Enterprise Architecture bist�r projekten vid modellering av inre arkitetur, men tar inget �garskap f�r modellerna.

Referensarkitekturen �r framtagen gemensamt f�r "3R" (tre regioner: VGR, Region Sk�ne, SLL), men kan p�f�ras restriktioner drivna av regionala krav. Dessa region- eller tj�nstedom�n-specifika anvisningar kallas _profiler_. 

# Den yttre arkitekturen 

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Logisk_arkitektur_Yttre_ark_Refmodell.png)

_Bilden visar referensmodellen f�r den yttre arkitekturen._ 

Den yttre arkitekturen best�r av ett antal _verksamhetsdom�ner_ (ex V�rd, L�kemedel etc), som i sin tur inneh�ller ett antal _tj�nstedom�ner_. Varje tj�nstedom�n inneh�ller en eller flera _integrationstj�nster_. En integrationstj�nst �r antingen _orkestrerande_ eller _atom�r_. 

## Orkestrerande integrationstj�nster 

En orkestrerande integrationstj�nsts syfte �r att orkestrera en process. De har ett prim�rt gr�nssnitt samt en eller flera s� kallade _partner-l�nkar_. Det prim�ra gr�nssnittet har som regel bara en operation, vars semantik d�rf�r �r likv�rdig med tj�nsten som helhet. Orkestrerande processer definieras allts� i termer av den process de orkestrerar, snarare �n av en upps�ttning operationer. Processbeskrivningen kan ses som en del av tj�nstedefinitionen.

En partner-l�nk �r ett beroende till en atom�r integrationstj�nst. De atom�ra integrationstj�nsterna kan vara synkrona (uppdrag/svar), asynkrona env�gs eller asynkrona tv�v�gs. F�r l�nkar till asynkrona tv�v�gstj�nster tillkommer en svarstj�nst, genom vilken partnern, dvs de atom�ra tj�nsten, levererar det asynkrona svarsmeddelandet. Denna svarstj�nst �gs av den atom�ra tj�nsten och h�r till dess tj�nstedom�n men m�ste implementeras av den orkestrerande tj�nsten. 

En asynkron tv�v�gstj�nst kan ocks� innefatta en svarstj�nst f�r att ta emot felmeddelanden, vilken, p� samma vis som svarstj�nsten, implementeras av den orkestrerande tj�nsten. 

�ven den orkestrerande tj�nten i sig kan vara synkron eller asynkron, dvs dess prim�ra gr�nssnitt/operation kan vara antingen synkron eller asynkron. 

## Atom�ra integrationstj�nster 

De atom�ra tj�nsternas gr�nssnitt �r just gr�nssnitt i traditionell bem�rkelse. De representerar ett informationsobjekt eller en uppgift och d�rmed associerade operationer. En atom�r tj�nst har inga beroenden till andra tj�nster. De representerar atom�ra transaktioner med ickefunktionella krav p� "allt eller inget". En atom�r integrationstj�nst kan vara synkron eller asynkron. 

Definitionen av en atom�r integrationstj�nst g�r inte n�gra antaganden om hur implementationen ser ut, denna arkitektur definieras av den inre arkitekturen.

### Synkrona, atom�ra tj�nster 

En synkron tj�nst definieras av traditionella uppdrag/svar-operationer. 

### Asynkrona, atom�ra tj�nster 

En asynkron tj�nst kan vara antingen env�gs- eller tv�v�gs. I b�da fallen finns ett uppdragsgr�nssnitt med env�gsoperationer (utan svar). I fallet tv�v�gstj�nst finns dessutom ett svarsgr�nssnitt � ocks� detta med env�gsoperationer. Svarsgr�nssnittet m�ste realiseras av den eller de orkestrerande tj�nst(er) som skall anropa den asynkrona integrationstj�nsten, dvs som har en partnerl�nk till den.  

Asynkrona env�gstj�nster anv�nds i f�rsta hand f�r att synkronisera information som f�ds ur systemarvet. 

Asynkrona tv�v�gstj�nster �r till f�r att m�jligg�ra asynkron orkestrering fr�n en orkestrerande integrationstj�nst. Dessa tj�nster kan vara av batch-liknande karakt�r, eller av andra sk�l l�mpa sig b�st f�r asynkron integration.

Som vi s�g ovan �r �garskap av gr�nssnitt olika f�r orkestrerande och f�r atom�ra integrationstj�nster. Atom�ra integrationstj�nster �ger s�v�l det producerande som eventuella konsumerande gr�nssnitt (dvs svarsgr�nssnitten). Av detta f�ljer att orkestrerande integrationstj�nster endast �ger det prim�ra gr�nssnittet. Syftet med dessa �gasrskapsregler �r att beh�lla de atom�ra integrationstj�nsternas obereonde till sin omgivning.

## Exempel 
![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Logisk_arkitektur_Yttre_ark_exempel.png)

Bilden illustrerar tre tj�nstedom�ner, varav en (tj�nstedom�n B) �r en process-n�ra tj�nstedom�n best�ende av en orkestrerande integrationstj�nst. Tj�nstedom�n A och C best�r av ett antal atom�ra integrationstj�nster. Illustrationen visar inte att tj�nstedom�nerna i sin tur kan delas in i verksamhetsdom�ner.

Den orkestrerande tj�nsten i tj�nstedom�n B har tv� partnerl�nkar, en till en asynkron tv�v�gstj�nst i tj�nstedom�n A och en till en synkron tj�nst i tj�nstedom�n C.

Notera att svarsgr�nssnittet f�r en den asynkrona tv�v�gstj�nsten h�r hemma i tj�nstedom�n A. Detta f�rh�llande framg�r inte av illustrationen, d�r svarsgr�nssnittet felaktigt tycks �gas av den orkestrerande integrationstj�nsten (vilket skulle inneb�ra att det hamnar i fel tj�nstedom�n). 

# Den inre arkitekturen 
Aktivering av funktionalitet kr�ver inte integration eller integrationstj�nster. Integrationstj�nster syftar till att realisera integrationsbehov, mellan tj�nstedom�ner. De teknologier och koncept p� vilka integrationstj�nster vilar, �r inte l�mpade f�r modularisering av funktionalitet i syfte att n� �teranv�ndning, reducera komplexitet eller standardisera implementationen av verksamhetsregler.

Vi beh�ver d�rf�r en inre arkitektur, som definierar principer f�r varje systems interna arkitektur. Den inre arkitekturen m�ste innefatta ett angreppss�tt f�r modularisering, som �r tillr�ckligt l�ttviktigt och tillr�ckligt v�l integrerat i vald realiseringsplattform f�r att inte vara i konflikt med dessa m�l.

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Logisk_arkitektur_Inre_ark_Refmodell.png)

_Referensmodell f�r den inre arkitekturen._

Huvudentiteten i referensmodellen f�r den inre arkitekturen �r ett _system_. Grunden f�r modulariseringen inom system �r en enhet som kallas _verksamhetskomponent_, varje system best�r av ett antal, hierarkiskt ordande, verksamhetskomponenter. 

## Verksamhetskomponenter 

En verksamhetskomponent �r en relativt stor enhet som representerar ett v�l avgr�nsat funktionsomr�de/begrepp. Begreppet skall vara relevant f�r verksamheten och av tillr�cklig omfattning f�r att vara synligt i planer, funktionella beskrivningar, konfigurationsstyrning, �ndringshantering och leveranshantering. Det betyder att dess realisering kan sp�nna �ver s� v�l anv�ndargr�nssnitt, som verksamhetsregler och informationshanteringsregler. Detta g�ller oavsett komponentens typ, �ven om tyngdpunkten mellan skikten f�rskjuts beroende p� dess klassificering. 

En verksamhetskomponent klassificeras efter den typ av funktionalitet den representerar: processorienterad, informationsorienterad (entitetskomponent), adapter eller generell / st�djande karakt�r (plattformskomponent). 

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Logisk_arkitektur_Inre_ark_Verksamhetskomponent.png)

_En verksamhetskomponent och dess skikt._

En verksamhetskomponent kan best�r av upp till tre skikt, anslutningsskikt, verksamhetsskikt och resursskikt. Tyngdpunkten beror p� vilken typ av komponent det �r och i vissa fall kan n�got eller n�gra skikt uteslutas helt. 

Anslutningsskiktet inneh�ller gr�nssnitt i form av implementerade integrationstj�nster och anv�ndargr�nssnitt. 

Verksamhetsskiktet inneh�ller verksamhetsregler och resursskiktet inneh�ller informationshanteringsregler. 

### Processkomponent 
En processkomponents funktionalitet representerar en aktivitet eller process. De regler som allokeras till en processkomponent har ofta sitt ursprung i ett anv�ndningsfall eller processmodell. Processkomponenten har sin tyngdpunkt i verksamhets- och anslutningsskiktet. Anslutningsskiktet realiserar ofta integrationstj�nster (SOA-tj�nster), anv�ndartj�nster (t ex portlets, eller en dialog i en rik klient) eller b�de och. Om anslutningsskiktet i processkomponenten realiserar en orkestrerande integrationstj�nst (t ex i form av ett bpel-skript), saknas i regel �vriga skikt. 

Verksamhetsskiktet i en processkomponent �r av uppgiftsorienterad karakt�r. Om anslutningsskitet definierar en anv�ndardialog, kan distribuerad kommunikation kr�vas mellan anslutningsskiktet och verksamhetsskiktet (en s� kallad rik klient). Det �r dock �nskv�rt att anslutningsskiktet i detta fall delas upp i den distribuerade dialoghanteringen och en server-del med specifikt ansvar f�r att ansluta dialog-delen. P� s� s�tt minskas verksamhetsskiktets beroende till klienten. Man f�r dessutom en beredskap f�r att realisera sessionbaserad hantering p� server-sidan, vilket inte kan ske i verksamhetsskiktets tillst�ndsl�sa komponenttj�nster. 


### Entitetskomponent  
En _entitetskomponent_ (informationsorienterad) representerar regler f�r �tkomst och lagring av en logiskt sammanh�ngande delm�ngd av en informationsmodell. Dessa regler beskrivs i det undre av tre m�jliga skikt: resursskiktet. Det �verliggande verksamhetsskitet beskriver regler av mer bearbetande karakt�r, som sp�nner �ver flera av de �gda informationsobjekten. Dessa regler kan ocks� referera till andra � i hierarkin underordnade � entitetskomponenter. Regler som r�r presentation, fl�desstyrning och rent allm�nt att reagera p� h�ndelser fr�n omgivningen, beskrivs i det �versta skiktet, kallat anslutningsskikt. Anslutningsskiktet kan definiera ett anv�ndargr�nssnitt f�r administration av den �gda informationen. Detta ska inte vara ett processt�djande gr�nssnitt, utan enbart erbjuda informationstj�nster som �r h�rt kopplade till den �gda informationen. Anslutningsskiktet kan ocks� f�nga h�ndelser fr�n systemets omgivning genom att realisera integrationstj�nster. Mellan skikten definieras gr�nssnitt, som kallas komponenttj�nster. De �vers�tts direkt fr�n UML till plattformens motsvarighet f�r gr�nssnittsdefinitioner (t.ex. Java-interface). Verksamhetskomponenter samverkar s� v�l intern som mellan komponenttj�nster. Samverkan mellan verksamhetskomponenter sker alltid i harmoni med den hierarkiska struktur i vilken verksamhetskomponenterna �r inordnade. Integration mellan komponenttj�nsterna till�ts bara inom ett system. Hur stor �r d� en entitetskomponent? En entitetskomponents ansvar t�cker den m�ngd regler, verksamhetstj�nster och dataaccesstj�nster som blir f�ljden av att ha �garskap f�r ett utsnitt om 5 � 40 instansklasser i en traditionellt modellerad "blomblad". (...med reservation f�r att HL7 st�ller detta m�tetal p� kant)

Transaktionshantering �r formaliserad med avseende p� samverkan mellan komponenttj�nster. Den komponenttj�nst (operation i tj�nsten) som ligger �verst i en anropskedja (alltid anropad fr�n anslutningsskiktet i den egna verksamhetskomponenten) ansvarar f�r all underliggande uppdatering av databaser koordineras i form av en atom�r transaktion. 
Krav p� beh�righetskontroll definieras genom policy p� operationer i komponenttj�nster. Beh�righetskrav �r naturligt ett ansvar f�r de funktioner som har kunskap kring det data som hanteras. Det finns dock stor potential f�r rationalisering och �kad robusthet, om policy kan representeras �ven i den tekniska realiseringen. S�v�l Java- som .Net-plattformen har en mekanism som l�mpar sig v�l f�r deklarativ anslutning till beh�righetsfunktionen. I Java-plattformen kan anrop till beh�righetsfunktionen generaliseras till s.k. Annoteringar. Motsvarigheten i .Net kallas Attribut. Detta f�ruts�tter att anslutningsskiktet har en generell - och helst transparent - mekanism f�r att tillg�ngligg�ra biljett-information via tr�dkontexten. 

Denna pl�tsliga tekniska djupdykning kan tyckas malplacerad. Den �r dock viktig f�r att underbygga f�rtroende f�r ansatsens realiserbarhet. Om vi associerat ansvaret f�r beh�righetskontroll till integrationstj�nster (d.v.s. anslutningsskiktet f�r verksamhetskomponenter som realiserar integrationstj�nster), hade vi introducerat en risk f�r redundans. Verksamhetskomponenter anropar varandra via komponenttj�nster. En komponenttj�nst i en entitetskomponent som anropas i tre led med ursprung i en processkomponent m�ste fortfarande ta ansvar f�r beh�righetskontroll f�r den informations�tkomst entitetskomponenten ansvarar f�r.

### Adapterkomponent 
Adapterkomponenter anv�nds f�r att anropa funktioner som inte har interoperabilitet enligt referensarkitekturen, dvs externa system som *inte* erbjuder tj�nster enligt den yttre arkitekturen.

### Plattformskomponent  

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Logisk_arkitektur_Plattformstjanster.png)

_Exempel plattoformskomponenter_

En plattformskomponent �r en komponent av generell/st�djande karakt�r, vanligtvis tekniskt orienterad.

Plattformskomponenter som bed�ms vara av allm�nt v�rde � �ven utanf�r det system de tillh�r, kan  propageras till verksamhets/system�vergripande plattformsfunktioner. Dessa �gs d� av EA-ramverket, som kan s�gas representera en "virtuell" dom�n uppdelad i tekniska tj�nstedom�ner i syfte att inordna delade plattformskomponenter i referensarkitekturens strukturer.

## Exempel  

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Logisk_arkitektur_Inre_ark.png)

_Bilden illustrerar ett system och dess verksamhetskomponenter_

Tv� av processkomponenterna i bilden realiserar inte n�gon integrationstj�nst, men har trots detta ett anslutningsskikt. Det inneb�r att komponenterna definierar en eller flera anv�ndartj�nster.



# Samverkan yttre och inre arkitektur 

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Logisk_arkitektur_Samverkan.png)

_Bilden illustrerar samverkan mellan yttre och inre arkitektur._

En m�ngd samverkande verksamhetskomponenter bildar ett System. Samverkan mellan system kallas integration och ska ske via atom�ra integrationstj�nster som koordineras av orkestrerande integrationstj�nster, enligt principer definierade av den yttre referens arkitekturen. Grunden f�r vad som bildar ett system, �r i idealfallet den samma som f�r en tj�nstedom�n. Bilden illustrerar ett schematiskt exempel p� detta f�rh�llande.
 
Tj�nstedom�nens integrationstj�nster utg�r systemets gr�nsyta. Tj�nstedom�n "A" ovan representerar ett typiskt operativt verksamhetsst�d f�r en del av v�rdprocessen. Systemet kan ha upphandlats av en leverant�r. Tj�nstedom�nens (och systemet) funktionella ansvar definieras av en "blombladsmodell" och den funktionalitet den syftar till att underst�da. System "C" i bilden �r av samma karakt�r. Enterprise Architecture f�r 3R har definierat de integrationstj�nster som kr�vs f�r att funktionaliteten ska kunna integreras i den �vergripande v�rdprocessen. Integrationstj�nsterna representerar m.a.o. de strategiska behoven av integration av verksamhetens processer. Tj�nstedom�nen "B" representerar d�remot sj�lva integrationen av v�rdprocessen (eller en viktig aspekt av integrationen). Den best�r s�ledes huvudsakligen av orkestrerande integrationstj�nster. Dessa realiseras av ett f�r dom�nen vigt system � n�mligen System "B". System "B" �r uppbyggt av sinsemellan oberoende processkomponenter. Var och en av dessa realiserar en orkestrerande integrationstj�nst. De best�r s�ledes bara ett anslutningsskikt med t�nkt realisering i WS-BPEL.

# Exempel profil 
Profiler anv�nds f�r att reducera frihetsgraden f�r ett specifikt system eller organisation. En profil kan ocks� anv�ndas f�r att h�rleda nya termer fr�n existerande. Nedanst�ende profil-exempel illustrerar b�da fallen.

  1.  Integrationstj�nster realiseras uteslutande av Entitetskomponenter.
  1.  Entitetskomponenter exporterar (publicerar) inte anv�ndartj�nster.
  1.  Entitetstj�nsterna i Resursskiktet realiseras m.h.a. HTBs datatj�nster 
  1.  En Till�mpning definieras som en eller flera Process-komponenter begr�nsade av f�ljande regler:
    1.  Anslutningsskikt med enbart Anv�ndartj�nster (Integrationstj�nster publiceras ej). 
    1.  Resursskikt saknas.
    1.  Komponenttj�nster i andra verksamhetskomponenter refereras ej.




 
