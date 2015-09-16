



#Utv�rdering av teknisk tillg�nglighet

##Sammanfattning
_Detta dokument inneh�ller riktlinjer f�r utv�rdering av en webbl�snings tekniska tillg�nglighet._

_Med tillg�nglighet avses i detta sammanhang att gr�nssnittskoden ska fungera f�r alla, oavsett om man har n�got funktionshinder och oavsett vilken webbl�sare eller vilket operativsystem man anv�nder._

_Dokumentets m�lgrupp �r dels gr�nssnitts- och systemutvecklare som ska leverera webbl�sningar, dels best�llare som vill kvalitetskontrollera leveranser. Relativt goda kunskaper om webbutveckling, s�rskilt gr�nssnittsprogrammering, f�ruts�tts._

##Inledning
Ett mycket viktigt led i kvalitetss�kringen av all gr�nssnittsrelaterad kod �r att s�kerst�lla att den �r korrekt skriven, det vill s�ga f�ljer de specifikationer som finns och �r skriven enligt god programmeringssed.

En del i detta �r att s�kerst�lla att alla webbl�sningar �r tillg�ngligt konstruerade och d�rmed fungerar med alternativa webbl�sare och hj�lpmedel f�r funktionshindrade.

Exempel p� alternativa webbl�sare �r s�dana som anv�nds i mobiltelefoner, i handdatorer, eller p� persondatorer som anv�nder mindre vanliga operativsystem.

Hj�lpmedel f�r funktionshindrade kan vara sk�rml�sarprogram eller brailleterminaler, men �ven funktioner som textf�rstoring och tangentbordsnavigering, som tillhandah�lls av de allra flesta webbl�sare, m�ste g� att anv�nda.

I detta dokument beskrivs hur kontroll av teknisk tillg�nglighet g�r till. Kontrollen ber�r endast i begr�nsad omfattning hur tillg�ngligt skrivet eller presenterat sj�lva inneh�llet �r. Det �r i huvudsak en fr�ga f�r interaktionsdesigners, grafiska formgivare och redakt�rer.

## Riktlinjer 
Generellt g�ller att de riktlinjer som beskrivs i W3C:s [WCAG 2.0](http://www.w3.org/TR/WCAG20/ ) �r de som ska f�ljas. Om inga s�rskilda sk�l finns b�r webbl�sningar uppn� [niv� AA](http://www.w3.org/TR/WCAG20/#conformance-reqs ) samt applicerbara niv� AAA-riktlinjer.

Se �ven den svenska motsvarigheten p� [V�gledning f�r webbutveckling](http://www.webbriktlinjer.se/ ) (f�r n�rvarande under utveckling p� [Betaversion av v�gledning f�r webbutveckling](http://beta.webbriktlinjer.se/ )).

##Begr�nsningar med automatisk kontroll av tillg�nglighet
Det �r mycket viktigt att vara medveten om att det inte g�r att g�ra n�gon fullst�ndig kontroll av tillg�nglighet med hj�lp av automatiserade verktyg. Anledningen �r att tillg�nglighet handlar om hur anv�ndbart ett dokument eller en webbplats �r f�r m�nniskor. I dagsl�get (och inom �versk�dlig framtid) �r det inte m�jligt att p� ett tillfredsst�llande s�tt utf�ra s�dana kontroller utan medverkan av m�nsklig expertis.

Dock finns tj�nster som kan fungera som st�d vid utv�rderingen. Vissa kontrollpunkter kan ocks� verifieras p� ett p�litligt s�tt med hj�lp av automatiserade verktyg.

##Onlinetj�nster f�r utv�rdering av tillg�nglighet
F�rutom de tj�nster som beskrivs i kravdokumenten f�r validering av uppm�rkningskod och stilmallar finns ett antal onlinetj�nster som kan anv�ndas som ett st�d vid utv�rderingen av ett dokuments tekniska tillg�nglighet. 

  * [NetRelations Inspector](http://inspector.netrelations.se/ )
  * [WAVE](http://wave.webaim.org/ )
  * [TAW](http://www.tawdis.net/taw3/cms/en )

Att anv�nda dessa verktyg kr�ver inga avancerade f�rkunskaper, men f�r att utv�rdera resultaten p� ett korrekt s�tt kr�vs expertkunskaper inom tillg�nglighet.

##Till�gg till webbl�sare
Vissa verktyg finns ocks� som till�gg till webbl�sare. H�r f�ljer n�gra exempel.

###Firefox

  * [WAVE Toolbar](http://wave.webaim.org/toolbar )
  * [Web Developer Extension](http://chrispederick.com/work/webdeveloper/ )
  * [://addons.mozilla.org/en-US/firefox/addon/wcag-contrast-checker/ WCAG Contrast checker](https)

###Internet Explorer

  * Internet Explorer 8 och senare har ett utm�rkt utvecklarverktyg inbyggt, s� f�r den som vill anv�nda Internet Explorer �r en mycket stark rekommendation att uppgradera till version 8 eller senare.
  * [Web Accessibility Toolbar](http://www.paciellogroup.com/resources/wat-ie-about.html )

##Granskningsf�rfarande
H�r f�ljer en steg-f�r-steg-beskrivning av hur kontrollen av teknisk tillg�nglighet ska utf�ras. Granskningen omfattar s�v�l manuella som automatiska kontroller.

*Notera att detta inte p� n�got s�tt �r en utt�mmande granskning.* Tillg�nglighetsproblem kan finnas �ven om inga problem noteras, men de problem som orsakar st�rst ol�genhet b�r f�ngas upp.

  1.  *Validera HTML* med hj�lp av W3C:s tj�nst f�r validering av uppm�rkningskod, en gratistj�nst som finns p� http://validator.w3.org/.
  1.  *Validera CSS* med hj�lp av W3C:s tj�nst f�r validering av stilmallskod, en gratistj�nst som finns p� http://jigsaw.w3.org/css-validator/.
  1.  Kontrollera hur *alternativtext* f�r bilder anv�nds. F�r dekorativa bilder ska `alt`-attributet inneh�lla en tom str�ng (`alt=""`). Om bilden inneh�ller text ska `alt`-attributet inneh�lla motsvarande text. Om bilden �r l�nkad ska `alt`-attributet beskriva vart l�nken leder. Web Developer Toolbar erbjuder ett enkelt s�tt att kontrollera detta: "Images/Replace Images With Alt Attributes".
  1.  Kontrollera att *inga tabeller anv�nds f�r layout*. HTML-tabeller ska endast anv�ndas f�r att presentera information i tabellformat. Det enklaste s�ttet att kontrollera om layouttabeller anv�nds �r att anv�nda Web Developer Extension och v�lja "Outline/Outline Table Cells". Om omr�den som inte �r datatabeller blir inramade anv�nder webbplatsen eller funktionen tabeller f�r layout.
  1.  *Datatabeller* ska vara korrekt kodade. F�r att data presenterat med HTML-tabeller ska bli tillg�ngligt kr�vs att tabellerna �r kodade p� r�tt s�tt och anv�nder de tillg�nglighetsrelaterade element och attribut som finns i HTML.
  1.  St�ng av !JavaScript och kontrollera att webbplatsen eller funktionen fortfarande g�r att anv�nda (om �n inte p� exakt samma s�tt eller lika smidigt). Detta g�rs enklast genom att anv�nda Web Developer Extension och v�lja "Disable/Disable !JavaScript".
  1.  *�ka textstorleken* i webbl�saren. Dels ska textstorleken faktiskt g� att �ndra (g�ller Internet Explorer f�r Windows), dels ska inget inneh�ll f�rsvinna eller bli ol�sligt n�r textstorleken har �kats inom rimliga gr�nser (200% enligt WCAG 2.0). Observera att denna punkt handlar om enbart �kad textstorlek, inte den funktion som �kar storleken p� allt inneh�ll.
  1.  Kontrollera att *rubriker anv�nds* och anv�nds p� r�tt s�tt. Detta g�rs enklast genom att anv�nda Web Developer Extension och v�lja "Information/View Document Outline".
  1.  *St�ng av CSS* och kontrollera att webbplatsen eller funktionen fortfarande g�r att anv�nda. Detta g�rs enklast genom att anv�nda Web Developer Extension och v�lja "CSS/Disable Styles/All Styles".
  1.  *Kontrollera f�rgkontraster* f�r text. Bra verktyg f�r detta �r [Contrast Analyser](http://www.paciellogroup.com/resources/contrast-analyser.html ) och [://addons.mozilla.org/en-US/firefox/addon/wcag-contrast-checker/ WCAG Contrast checker](https).
  1.  *L�gg undan musen* och kontrollera att det g�r att navigera p� webbl�sningen samt anv�nda den eller de funktioner som tillhandah�lls enbart med hj�lp av tangentbordet. 
  1.  *Formul�r* ska vara uppbyggda p� r�tt s�tt. Till exempel ska alla inmatningsf�lt ha en f�rklarande f�ltetikett, och den ska vara explicit ihopkopplad med f�ltet. "Forms/View Form Information" i Web Developer Extension underl�ttar vid denna kontroll. I tabellen "Elements" listas de inmatningsf�lt som finns i respektive formul�r, och i kolumnen "Label" visas respektive f�lts etikett.
  1.  *Inga insticksprogram* ska kr�vas. Exempel p� insticksprogram �r Silverlight och Flash. L�sningar ska i st�llet f�rlita sig p� och anpassa sig efter webbl�sarnas st�d f�r webbstandarder.
  1.  Kontrollera om *ramar* (`frame`- eller `iframe`-element) anv�nds. Detta kan man antingen g�ra genom att kontrollera koden manuellt, eller genom att anv�nda ett verktyg som Web Accessibility Toolbar f�r att synligg�ra eventuella ramar: "Structure/Show Frames". Om ramar anv�nds (vilket b�r undvikas) ska de namnges med `title`-attribut som f�rtydligar deras inneh�ll eller syfte.

##Tolkning av resultaten
F�r godk�nt resultat kr�vs att inga fel eller problem identifieras vid granskningen. Expertkunskap inom tillg�nglighet kr�vs f�r att kunna tolka resultaten av vissa granskningspunkter. 

##�tg�rdande av fel
Tillg�nglighetsproblem beror oftast antingen p� felaktigheter i de sidmallar som webbl�sningen anv�nder eller p� att inneh�ll har matats in p� ett felaktigt s�tt. Det kan d�rf�r vara systemf�rvaltaren, redakt�ren, eller en kombination av dessa som �r ansvariga f�r att korrigera uppt�ckta problem. Om fel inte kan �tg�rdas ska de dokumenteras.

##Referenser
  1.  !NetRelations Inspector: http://inspector.netrelations.se/
  1.  WAVE: http://wave.webaim.org/
  1.  TAW: http://www.tawdis.net/taw3/cms/en
  1.  Firefox: http://www.mozilla.com/firefox/
  1.  Internet Explorer: http://www.microsoft.com/ie/
  1.  Web Developer Extension: http://chrispederick.com/work/webdeveloper/
  1.  Web Accessibility Toolbar: http://www.paciellogroup.com/resources/wat-ie-about.html
  1.  W3C Markup Validation Service: http://validator.w3.org/
  1.  W3C CSS Validation Service: http://jigsaw.w3.org/css-validator/
  1.  Contrast Analyser: http://www.paciellogroup.com/resources/contrast-analyser.html
  1.  WCAG Contrast checker: https://addons.mozilla.org/en-US/firefox/addon/wcag-contrast-checker/
