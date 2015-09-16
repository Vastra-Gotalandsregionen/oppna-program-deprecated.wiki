



#Riktlinjer f�r HTML

##Inneh�ll


*Riktlinjer f�r HTML
 *Inneh�ll
 *Sammanfattning
 *Inledning
 * HTML-versioner 
 *Allm�nna riktlinjer
  *Ange dokumentets spr�k
  *�verspecificera inte
*"#" class
*"#" class
*"#" class
   *Anv�nd enhetlig namngivning f�r klasser och id
  *Undvik inline-CSS
  *Undvik event handlers i HTML-kod
 *Validering
  *W3C:s tj�nst f�r validering av uppm�rkningskod
  *Till�gg till webbl�sare
   *Web Developer Extension (Firefox)
   *HTML Validator Extension (Firefox)
   *Internet Explorer Developer Toolbar
  *Tolkning av resultaten
  *�tg�rdande av fel
 *Referenser

##Sammanfattning
_Detta dokument inneh�ller riktlinjer f�r hur man skriver och kvalitetss�krar HTML-kod som ska anv�ndas i �ppna program-l�sningar. Med HTML avses h�r b�de HTML 4.01, HTML5 och XHTML._

_Dokumentets m�lgrupp �r dels gr�nssnitts- och systemutvecklare som ska leverera webbl�sningar, dels best�llare som vill kvalitetskontrollera leveranser. Goda kunskaper om gr�nssnittsprogrammering f�ruts�tts._

##Inledning
Ett mycket viktigt led i kvalitetss�kringen av all gr�nssnittsrelaterad kod som anv�nds f�r webbl�sningar �r att s�kerst�lla att den �r korrekt skriven, det vill s�ga f�ljer de specifikationer som finns och �r skriven enligt god programmeringssed.

Men att skriva bra HTML-kod handlar om mer �n att se till att den validerar. Det finns en m�ngd andra saker man beh�ver ta h�nsyn till f�r att slutresultatet ska bli tillg�ngligt, interoperabelt och enkelt att underh�lla. H�r beskrivs en del av de mest grundl�ggande sakerna man b�r t�nka p�.

## HTML-versioner 
F�r uppm�rkning av webbdokument finns flera olika varianter av HTML och XHTML som kan anv�ndas. Tidigare har [XHTML 1.0 Strict](http://www.w3.org/TR/xhtml1/ ) rekommenderats som f�rstahandsval. Nu (i slutet av 2011) har dock [HTML5](http://www.w3.org/TR/html5/ ) blivit s�pass stabilt och webbl�sarst�det blivit s� bra att s� l�nge det inte finns n�gra speciella sk�l att v�lja HTML 4.01 eller XHTML 1.0 b�r nystartade projekt anv�nda sig av HTML5.

HTML5 har mindre strikta syntaxkrav �n XHTML, men f�r att underl�tta samarbete mellan utvecklare och g�ra HTML-kod enklare att l�sa b�r XHTML-lik syntax anv�ndas.

Det vill s�ga:

  * Skriv alla tagg- och attributnamn med gemener
  * Omge alla attributv�rden med citationstecken
  * Avsluta alla icke-tomma element explicit (HTML5 till�ter att man utel�mnar vissa avslutande taggar, som `</p>` och `</li>`, men det f�rs�mrar kodens l�sbarhet och �r inte kompatibelt med XHTML)
  * Avsluta tomma element explicit (`<br />` i st�llet f�r `<br>`)

N�r man anv�nder HTML5 m�ste man ocks� g�ra det p� ett s�tt som inte st�ller till med problem i �ldre webbl�sare. Dit h�r i f�rsta hand Internet Explorer 8 och tidigare, som inte kan applicera CSS p� de nya elementen i HTML5. Som vid all gr�nssnittutveckling g�ller det att ha [Progressive Enhancement](http://en.wikipedia.org/wiki/Progressive_enhancement ) som en ledstj�rna och hela tiden vara medveten om hur �ldre webbl�sare hanterar nya element och attribut.

##Allm�nna riktlinjer
H�r f�ljer ett antal allm�nna riktlinjer f�r HTML som dels underl�ttar underh�ll, dels g�r det enklare att uppn� ett fullgott resultat.

###Ange dokumentets spr�k
F�r att program, fr�mst talsynteser och s�kmotorer, ska kunna vara s�kra p� vilket talat spr�k dokumentets inneh�ll �r p� ska detta anges med hj�lp av attributet `lang` p� den �ppnande `html`-taggen. F�r ett dokument vars inneh�ll �r p� svenska ser det ut s� h�r:


    <html lang="sv">
    

Spr�ket anges med en kod enligt rekommendationerna i W3C:s dokument [Language tags in HTML and XML](http://www.w3.org/International/articles/language-tags/ ).

###�verspecificera inte
Ett vanligt misstag �r att anv�nda on�digt m�nga klasser i HTML-koden. N�r till exempel en lista ska m�rkas upp �r det n�stan aldrig n�dv�ndigt att ge varje listelement ett `class`-attribut. B�de CSS och !JavaScript kan komma �t de enskilda listelementen �nd� genom att utg� fr�n sj�lva listelementet.

Undvik att skriva s� h�r:


    <ul class="news-list">
        <li class="news-list-item">
            <a href#"#" class"news-list-link"></a>
        </li>
        <li class="news-list-item">
            <a href#"#" class"news-list-link"></a>
        </li>
        <li class="news-list-item">
            <a href#"#" class"news-list-link"></a>
        </li>
    </ul>
    

Det �r n�stan alltid fullt tillr�ckligt, och d�rmed b�ttre, att skriva s� h�r:


    <ul class="news-list">
        <li>
            <a href="#"></a>
        </li>
        <li>
            <a href="#"></a>
        </li>
        <li>
            <a href="#"></a>
        </li>
    </ul>
    

Motsvarande CSS skulle i det f�rsta fallet kunna se ut s� h�r:


    .news-list .news-list-item .news-list-link { }
    

Men detta �r fullt tillr�ckligt och mycket enklare att l�sa:


    .news-list a { }
    

####Anv�nd enhetlig namngivning f�r klasser och id
Ytterligare en stilfr�ga som underl�ttar samarbetet mellan olika utvecklare �r att anv�nda samma skrivregler f�r id och klassnamn. En tumregel �r att anv�nda enbart gemener och separera klasser eller id som best�r av flera ord med bindestreck. Exempel:


    <div id="login-status"> </div>
    
    <div class="search-module"> </div>
    

###Undvik inline-CSS
Undvik att ange CSS med hj�lp av `style`-attribut. Det f�rsv�rar underh�ll, saknar st�d f�r media-specifik CSS och g�r att webbl�sare inte kan cacha CSS-koden. All CSS b�r i f�rsta hand specificeras i externa filer och endast i undantagsfall i `style`-element i `head`-elementet eller i sista hand i `style`-attribut.

###Undvik event handlers i HTML-kod
Skriv inga event handlers som `onload` eller `onclick` f�r !JavaScript direkt i HTML-koden. Anv�nd alltid externt laddad !JavaScript och applicera event handlers med hj�lp av det JavaScriptramverk som anv�nds i projektet (normalt YUI eller jQuery).

##Validering
Ta f�r vana att validera all HTML regelbundet, och s�rskilt f�re leverans. Validering �r en utm�rkt hj�lp f�r att kontrollera att inga misstag har slunkit in i koden, och korrekt skriven HTML �r en grundf�ruts�ttning f�r interoperabilitet, tillg�nglighet och framtidss�kring.

Det finns flera olika kostnadsfria verktyg som hj�lper till med validering av HTML.

###W3C:s tj�nst f�r validering av uppm�rkningskod
HTML valideras s�krast med hj�lp av W3C:s tj�nst f�r validering av uppm�rkningskod (h�danefter kallad HTML-valideraren), en gratistj�nst som finns p� http://validator.w3.org/.

I HTML-validerarens webbaserade gr�nssnitt kan man ange vilken kod som ska valideras genom att:

  * ange en URL
  * ladda upp en fil
  * klistra in sidans kod i ett textf�lt

Avancerade inst�llningar kan g�ras vid behov.

###Till�gg till webbl�sare
F�r att underl�tta valideringsarbetet kan man anv�nda diverse till�gg till webbl�sare f�r att slippa mata in sidans URL manuellt. Vissa webbl�sare har s�dana verktyg inbyggda.

####Web Developer Extension (Firefox)
F�r [Firefox](http://www.mozilla.com/firefox/ ) finns till�gget [Web Developer Extension](http://chrispederick.com/work/webdeveloper/ ) som har funktioner f�r att automatiskt ladda upp kod till HTML-valideraren. F�r att validera ett dokument laddar man det i webbl�saren och v�ljer "Tools/Validate HTML". Detta f�ruts�tter att dokumentet finns publikt �tkomligt, det vill s�ga att det inte �r skyddat av till exempel inloggning.

F�r att validera dokument som inte �r publikt �tkomliga kan man i st�llet v�lja "Tools/Validate Local HTML", varvid koden, inte sidans URL, skickas till HTML-valideraren.

####HTML Validator Extension (Firefox)
Ett annat till�gg f�r Firefox �r [HTML Validator Extension](http://users.skynet.be/mgueury/mozilla/ ). Till�gget kan st�llas in s� att det anv�nder samma algoritm som W3C:s HTML-validerare, vilket g�r det mycket p�litligt. Det kompletterar dessutom kodvalideringen med Tidy, ett verktyg som f�rutom kodsyntax kan varna f�r m�jliga tillg�nglighetsproblem.

Den rekommenderade inst�llningen f�r HTML Validator Extension �r "Serial", vilket inneb�r att koden f�rst kontrolleras med SGML-algoritmen (den som HTML-valideraren anv�nder) och sedan med Tidy. Denna kombination hj�lper till att hitta m�nga fel och potentiella orsaker till kompatibilitetsproblem.

HTML Validator Extension validerar automatiskt alla sidor man �ppnar i webbl�saren, och den g�r det lokalt utan att skicka n�gon kod till en annan server. Det g�r verktyget mycket l�mpligt f�r milj�er som �r inloggningsskyddade eller under utveckling, och att det alltid �r aktivt g�r att det �r mycket enkelt att kontrollera att man anv�nder korrekt HTML-syntax.

Notera dock att HTML Validator Extension tyv�rr inte har inbyggt st�d f�r HTML5. Det inneb�r att till�gget inte kan validera HTML5 utan att skicka koden till W3C:s valideringstj�nst.

####Internet Explorer Developer Toolbar
I Internet Explorer 8 och senare finns ett inbyggt utvecklingsverktyg som precis som Web Developer Extension automatiskt laddar upp den aktuella sidans kod till W3C:s valideringstj�nst.

###Tolkning av resultaten
F�r godk�nt resultat kr�vs att inga valideringsfel rapporteras. Undantag kan g�ras om felen beror p� element eller attribut som �r avsedda att f�rb�ttra webbl�sningens tillg�nglighet. Ett exempel p� det �r de fel som genereras av `role`-attribut och andra [WAI-ARIA](http://www.w3.org/TR/wai-aria/ )-relaterade attribut om man anv�nder dem med HTML 4.01 eller XHTML 1.0.

Om fel uppt�cks, se avsnittet "�tg�rdande av fel". �ven varningar b�r �tg�rdas (f�rutom varningar om att man anv�nder HTML5-validering).

###�tg�rdande av fel
Om HTML-valideraren hittar problem i koden som valideras listas de p� resultatsidan som fel och/eller varningar. F�r varje fel visas vilken rad det finns p� samt m�jliga orsaker till felet. Eftersom vissa typer av fel leder till flera f�ljdfel �r det mest effektiva tillv�gag�ngss�ttet vid �tg�rdande av valideringsfel att b�rja med det f�rsta rapporterade felet och d�refter validera igen.

##Referenser
  1.  XHTML 1.0 Strict: http://www.w3.org/TR/xhtml1/
  1.  HTML5: http://www.w3.org/TR/html5/
  1.  Progressive Enhancement http://en.wikipedia.org/wiki/Progressive_enhancement
  1.  W3C Markup Validation Service: http://validator.w3.org/
  1.  Firefox: http://www.mozilla.com/firefox/
  1.  Web Developer Extension: http://chrispederick.com/work/webdeveloper/
  1.  HTML Validator Extension: http://users.skynet.be/mgueury/mozilla/
  1.  Tidy: http://tidy.sourceforge.net/
  1.  WAI-ARIA: http://www.w3.org/TR/wai-aria/
