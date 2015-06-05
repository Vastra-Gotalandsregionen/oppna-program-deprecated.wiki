#labels Project-RA,Gränssnitt

#Utvärdering av teknisk tillgänglighet

##Sammanfattning
_Detta dokument innehåller riktlinjer för utvärdering av en webblösnings tekniska tillgänglighet._

_Med tillgänglighet avses i detta sammanhang att gränssnittskoden ska fungera för alla, oavsett om man har något funktionshinder och oavsett vilken webbläsare eller vilket operativsystem man använder._

_Dokumentets målgrupp är dels gränssnitts- och systemutvecklare som ska leverera webblösningar, dels beställare som vill kvalitetskontrollera leveranser. Relativt goda kunskaper om webbutveckling, särskilt gränssnittsprogrammering, förutsätts._

##Inledning
Ett mycket viktigt led i kvalitetssäkringen av all gränssnittsrelaterad kod är att säkerställa att den är korrekt skriven, det vill säga följer de specifikationer som finns och är skriven enligt god programmeringssed.

En del i detta är att säkerställa att alla webblösningar är tillgängligt konstruerade och därmed fungerar med alternativa webbläsare och hjälpmedel för funktionshindrade.

Exempel på alternativa webbläsare är sådana som används i mobiltelefoner, i handdatorer, eller på persondatorer som använder mindre vanliga operativsystem.

Hjälpmedel för funktionshindrade kan vara skärmläsarprogram eller brailleterminaler, men även funktioner som textförstoring och tangentbordsnavigering, som tillhandahålls av de allra flesta webbläsare, måste gå att använda.

I detta dokument beskrivs hur kontroll av teknisk tillgänglighet går till. Kontrollen berör endast i begränsad omfattning hur tillgängligt skrivet eller presenterat själva innehållet är. Det är i huvudsak en fråga för interaktionsdesigners, grafiska formgivare och redaktörer.

## Riktlinjer 
Generellt gäller att de riktlinjer som beskrivs i W3C:s [WCAG 2.0](http://www.w3.org/TR/WCAG20/) är de som ska följas. Om inga särskilda skäl finns bör webblösningar uppnå [http://www.w3.org/TR/WCAG20/#conformance-reqs nivå AA] samt applicerbara nivå AAA-riktlinjer.

Se även den svenska motsvarigheten på [Vägledning för webbutveckling](http://www.webbriktlinjer.se/) (för närvarande under utveckling på [http://beta.webbriktlinjer.se/ Betaversion av vägledning för webbutveckling]).

##Begränsningar med automatisk kontroll av tillgänglighet
Det är mycket viktigt att vara medveten om att det inte går att göra någon fullständig kontroll av tillgänglighet med hjälp av automatiserade verktyg. Anledningen är att tillgänglighet handlar om hur användbart ett dokument eller en webbplats är för människor. I dagsläget (och inom överskådlig framtid) är det inte möjligt att på ett tillfredsställande sätt utföra sådana kontroller utan medverkan av mänsklig expertis.

Dock finns tjänster som kan fungera som stöd vid utvärderingen. Vissa kontrollpunkter kan också verifieras på ett pålitligt sätt med hjälp av automatiserade verktyg.

##Onlinetjänster för utvärdering av tillgänglighet
Förutom de tjänster som beskrivs i kravdokumenten för validering av uppmärkningskod och stilmallar finns ett antal onlinetjänster som kan användas som ett stöd vid utvärderingen av ett dokuments tekniska tillgänglighet. 

  * [NetRelations Inspector](http://inspector.netrelations.se/)
  * [WAVE](http://wave.webaim.org/)
  * [TAW](http://www.tawdis.net/taw3/cms/en)

Att använda dessa verktyg kräver inga avancerade förkunskaper, men för att utvärdera resultaten på ett korrekt sätt krävs expertkunskaper inom tillgänglighet.

##Tillägg till webbläsare
Vissa verktyg finns också som tillägg till webbläsare. Här följer några exempel.

###Firefox

  * [WAVE Toolbar](http://wave.webaim.org/toolbar)
  * [Web Developer Extension](http://chrispederick.com/work/webdeveloper/)
  * [WCAG Contrast checker](https://addons.mozilla.org/en-US/firefox/addon/wcag-contrast-checker/)

###Internet Explorer

  * Internet Explorer 8 och senare har ett utmärkt utvecklarverktyg inbyggt, så för den som vill använda Internet Explorer är en mycket stark rekommendation att uppgradera till version 8 eller senare.
  * [Web Accessibility Toolbar](http://www.paciellogroup.com/resources/wat-ie-about.html)

##Granskningsförfarande
Här följer en steg-för-steg-beskrivning av hur kontrollen av teknisk tillgänglighet ska utföras. Granskningen omfattar såväl manuella som automatiska kontroller.

*Notera att detta inte på något sätt är en uttömmande granskning.* Tillgänglighetsproblem kan finnas även om inga problem noteras, men de problem som orsakar störst olägenhet bör fångas upp.

  1. *Validera HTML* med hjälp av W3C:s tjänst för validering av uppmärkningskod, en gratistjänst som finns på http://validator.w3.org/.
  1. *Validera CSS* med hjälp av W3C:s tjänst för validering av stilmallskod, en gratistjänst som finns på http://jigsaw.w3.org/css-validator/.
  1. Kontrollera hur *alternativtext* för bilder används. För dekorativa bilder ska `alt`-attributet innehålla en tom sträng (`alt#""`). Om bilden innehåller text ska `alt`-attributet innehålla motsvarande text. Om bilden är länkad ska `alt`-attributet beskriva vart länken leder. Web Developer Toolbar erbjuder ett enkelt sätt att kontrollera detta: �?Images/Replace Images With Alt Attributes�?.
  1. Kontrollera att *inga tabeller används för layout*. HTML-tabeller ska endast användas för att presentera information i tabellformat. Det enklaste sättet att kontrollera om layouttabeller används är att använda Web Developer Extension och välja �?Outline/Outline Table Cells�?. Om områden som inte är datatabeller blir inramade använder webbplatsen eller funktionen tabeller för layout.
  1. *Datatabeller* ska vara korrekt kodade. För att data presenterat med HTML-tabeller ska bli tillgängligt krävs att tabellerna är kodade på rätt sätt och använder de tillgänglighetsrelaterade element och attribut som finns i HTML.
  1. Stäng av !JavaScript och kontrollera att webbplatsen eller funktionen fortfarande går att använda (om än inte på exakt samma sätt eller lika smidigt). Detta görs enklast genom att använda Web Developer Extension och välja �?Disable/Disable !JavaScript�?.
  1. *Öka textstorleken* i webbläsaren. Dels ska textstorleken faktiskt gå att ändra (gäller Internet Explorer för Windows), dels ska inget innehåll försvinna eller bli oläsligt när textstorleken har ökats inom rimliga gränser (200% enligt WCAG 2.0). Observera att denna punkt handlar om enbart ökad textstorlek, inte den funktion som ökar storleken på allt innehåll.
  1. Kontrollera att *rubriker används* och används på rätt sätt. Detta görs enklast genom att använda Web Developer Extension och välja �?Information/View Document Outline�?.
  1. *Stäng av CSS* och kontrollera att webbplatsen eller funktionen fortfarande går att använda. Detta görs enklast genom att använda Web Developer Extension och välja �?CSS/Disable Styles/All Styles�?.
  1. *Kontrollera färgkontraster* för text. Bra verktyg för detta är [Contrast Analyser](http://www.paciellogroup.com/resources/contrast-analyser.html) och [https://addons.mozilla.org/en-US/firefox/addon/wcag-contrast-checker/ WCAG Contrast checker].
  1. *Lägg undan musen* och kontrollera att det går att navigera på webblösningen samt använda den eller de funktioner som tillhandahålls enbart med hjälp av tangentbordet. 
  1. *Formulär* ska vara uppbyggda på rätt sätt. Till exempel ska alla inmatningsfält ha en förklarande fältetikett, och den ska vara explicit ihopkopplad med fältet. �?Forms/View Form Information�? i Web Developer Extension underlättar vid denna kontroll. I tabellen �?Elements�? listas de inmatningsfält som finns i respektive formulär, och i kolumnen �?Label�? visas respektive fälts etikett.
  1. *Inga insticksprogram* ska krävas. Exempel på insticksprogram är Silverlight och Flash. Lösningar ska i stället förlita sig på och anpassa sig efter webbläsarnas stöd för webbstandarder.
  1. Kontrollera om *ramar* (`frame`- eller `iframe`-element) används. Detta kan man antingen göra genom att kontrollera koden manuellt, eller genom att använda ett verktyg som Web Accessibility Toolbar för att synliggöra eventuella ramar: �?Structure/Show Frames�?. Om ramar används (vilket bör undvikas) ska de namnges med `title`-attribut som förtydligar deras innehåll eller syfte.

##Tolkning av resultaten
För godkänt resultat krävs att inga fel eller problem identifieras vid granskningen. Expertkunskap inom tillgänglighet krävs för att kunna tolka resultaten av vissa granskningspunkter. 

##Åtgärdande av fel
Tillgänglighetsproblem beror oftast antingen på felaktigheter i de sidmallar som webblösningen använder eller på att innehåll har matats in på ett felaktigt sätt. Det kan därför vara systemförvaltaren, redaktören, eller en kombination av dessa som är ansvariga för att korrigera upptäckta problem. Om fel inte kan åtgärdas ska de dokumenteras.

##Referenser
  1. !NetRelations Inspector: http://inspector.netrelations.se/
  1. WAVE: http://wave.webaim.org/
  1. TAW: http://www.tawdis.net/taw3/cms/en
  1. Firefox: http://www.mozilla.com/firefox/
  1. Internet Explorer: http://www.microsoft.com/ie/
  1. Web Developer Extension: http://chrispederick.com/work/webdeveloper/
  1. Web Accessibility Toolbar: http://www.paciellogroup.com/resources/wat-ie-about.html
  1. W3C Markup Validation Service: http://validator.w3.org/
  1. W3C CSS Validation Service: http://jigsaw.w3.org/css-validator/
  1. Contrast Analyser: http://www.paciellogroup.com/resources/contrast-analyser.html
  1. WCAG Contrast checker: https://addons.mozilla.org/en-US/firefox/addon/wcag-contrast-checker/
