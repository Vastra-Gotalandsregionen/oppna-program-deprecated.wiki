



#Krav p� webbl�sare

##Sammanfattning
_Detta dokument inneh�ller riktlinjer f�r vilka krav som st�lls p� webbl�sare f�r att de ska erh�lla full funktionalitet och presentationskvalitet n�r de anv�nds med webbl�sningar inom �ppna program. Dokumentet inneh�ller �ven exempel p� aktuella webbl�sare som lever upp till dessa krav och som man d�rf�r ska basera funktionstest i webbl�sare p�._

_Dokumentets m�lgrupp best�r i f�rsta hand av best�llare som vill kvalitetskontrollera leveranser samt utvecklare och systemadministrat�rer som vill kontrollera att det de levererar h�ller �nskad kvalitet. Relativt goda kunskaper om gr�nssnittsprogrammering f�ruts�tts._

##Inledning
Utvecklingen av webbl�sare g�r allt mer mot b�ttre st�d f�r de �ppna standarder som ing�r i [Open Web Platform](http://en.wikipedia.org/wiki/Open_Web_Platform ), �ven kallade webbstandarder. D�rf�r ska �ven all gr�nssnittsrelaterad kod anv�nda sig av webbstandarder och undvika propriet�ra eller icke standardiserade element, attribut eller egenskaper.

Genom att separera all gr�nssnittskod i tre lager � struktur och inneh�ll, presentation samt beteende � blir det m�jligt att bibeh�lla en anv�ndbar och tillg�nglig grundfunktionalitet �ven utan presentations- och/eller beteendelagren.

F�r att uppn� full funktionalitet beh�ver en webbl�sare ha fullgott st�d f�r f�ljande:

  * *Struktur och inneh�ll:* [HTML 4.01](http://www.w3.org/TR/html4/ ) eller senare
  * *Presentation:* [CSS 2.1](http://www.w3.org/TR/CSS21/ ) eller senare
  * *Beteende:* [DOM Level 2](http://www.w3.org/DOM/DOMTR#dom2 ) eller senare

Dock ska st�d f�r HTML 4.01 (vilket i praktiken �ven inneb�r �ven [XHTML 1.0](http://www.w3.org/TR/xhtml1/ )) vara tillr�ckligt f�r att kunna ta del av informationen och anv�nda webbl�sningar p� en _grundl�ggande_ niv�. Det finns allts� i det fallet inga krav p� bibeh�llen presentation (CSS) eller kompletterande gr�nssnittsfunktionalitet (!JavaScript) � det beh�ver inte se likadant ut eller fungera p� precis samma s�tt.

Ingen befintlig webbl�sare har hundraprocentigt och helt felfritt st�d f�r n�gon av de angivna rekommendationerna. D�rf�r m�ste vissa avvikelser accepteras och hanteras. Exempel p� s�dana avvikelser �r det ofullst�ndiga st�det f�r CSS 2.1 i Internet Explorer 7 och �ldre samt avsaknad av st�d f�r HTML5 och CSS 3 i Internet Explorer 8 och �ldre.

*Det �r viktigt att f�rst� och acceptera att webbl�sningar inte n�dv�ndigtvis ser exakt likadana ut i olika webbl�sare. Vissa skillnader i presentation �r ofr�nkomliga och helt i linje med webbens heterogenitet.*

##Aktuella webbl�sare
Att namnge specifika webbl�sare och versioner av dem �r vanskligt eftersom utvecklingen g�r snabbt. De allm�nna kraven p� vad webbl�sare ska st�dja samt en professionell bed�mning kommer att beh�va anv�ndas fr�n fall till fall.

Det som kan s�gas �r vilka webbl�sare som i nul�get (vid detta dokuments senaste uppdatering) anses ha tillr�ckligt bra st�d f�r webbstandarder f�r att uppn� full funktionalitet och fullgod presentation.

Man kan dela in webbl�sare i olika familjer beroende p� vilken renderingsmotor de anv�nder. F�ljande familjer, med exempel p� webbl�sare, �r tillr�ckligt spridda och moderna f�r att de ska vara relevanta att testa i:

  * [Gecko](http://en.wikipedia.org/wiki/Gecko_%28layout_engine%29 ) (Firefox)
  * [WebKit](http://en.wikipedia.org/wiki/WebKit ) (Chrome, Safari)
  * [Presto](http://en.wikipedia.org/wiki/Presto_%28layout_engine%29 ) (Opera)
  * [Trident](http://en.wikipedia.org/wiki/Trident_%28layout_engine%29 ) (Internet Explorer f�r Windows)

I dagsl�get g�ller f�ljande "basversioner" av olika webbl�sare som ing�r i dessa familjer:

  * Firefox 4
  * Chrome 14
  * Safari 5
  * Opera 11
  * Internet Explorer 7 (se dock separat avsnitt om Internet Explorer-versioner)

I dessa versioner och senare b�r s�v�l presentation som funktionalitet vara fullgod, med undantag f�r Internet Explorer (se nedan). Nyare versioner, eller helt nya webbl�sare som inte n�mns h�r, b�r inte framkalla problem s�vida inte deras st�d f�r webbstandarder f�rs�mras, vilket f�r anses som mindre troligt.

## Internet Explorer-versioner 
Det �r inte f�rr�n i version 9 som IE har f�tt acceptabelt st�d f�r [HTML5](http://www.w3.org/TR/html5/ ) och [CSS 3](http://www.w3.org/Style/CSS/current-work ). Uppgraderingstakten f�r IE �r dessutom betydligt l�ngsammare �n f�r �vriga webbl�sare, vilket g�r att �ldre versioner fortfarande anv�nds av relativt m�nga, beroende p� vilken m�lgrupp man har. Det inneb�r att �ldre versioner av IE blir specialfall som man kan hantera p� olika s�tt.

  1.  Godta sk�nhetsfel och avsaknad av visuella "finesser" som rundade h�rn, fallskuggor, toningar med mera
  1.  Anv�nd l�sningar som [CSS3 PIE](http://css3pie.com/ ) f�r att emulera vissa delar av CSS 3
  1.  Implementera rundade h�rn och andra visuella effekter som bygger p� CSS 3 p� gammaldags s�tt med extra HTML-element och bilder

Vilken strategi man v�ljer beror p� m�lgrupp och hur viktigt det �r att den visuella formen bibeh�lls. En generell rekommendation �r �nd� att s� l�ngt det �r m�jligt acceptera att webbl�sningar inte kommer att se lika bra ut i �ldre webbl�sare. Det sparar tid vid utvecklingen och snabbar upp webbl�sningen f�r bes�karen eftersom man inte beh�ver implementera hack och skriptberoende l�sningar som tar tid att ladda ned och rendera.

## �ldre webbl�sare 
F�r �ldre webbl�sare g�ller generellt att de antingen visar gr�nssnittet med vissa sk�nhetsfel eller att de visar gr�nssnittet helt utan extern form, det vill s�ga enbart baserat p� sina egna f�rdefinierade stilmallar. �ldre versioner av Firefox, Chrome, Safari och Opera �n de som anges som basversioner ger i m�nga fall acceptabel funktionalitet och presentation.

Nedlagda webbl�sare som Netscape 4 och Internet Explorer f�r Mac OS n�r inte upp till den niv� som kr�vs f�r full funktionalitet och fullgod presentation. D�rf�r blir deras funktionalitet begr�nsad till den som uppn�s med enbart HTML-lagret.

Internet Explorer 6 har inte heller det st�d f�r webbstandarder som kr�vs av en modern webbl�sare, men den anv�nds av tillr�ckligt m�nga f�r att det �r v�rt att kontrollera att gr�nssnittet �tminstone fungerar hj�lpligt i den. Sk�nhetsfel �r godtagbara.

Mer information om denna typ av strategi f�r webbl�sarst�d finns i [Graded Browser Support](http://yuilibrary.com/yui/docs/tutorials/gbs/ ) p� Yahoo! Developer Network.

Inga versioner av n�gon webbl�sare ska medvetet utest�ngas.

##Tolkning av resultaten
Eventuella problem som uppst�r vid testning i webbl�sare kan delas in i tv� grupper � sk�nhetsfel och funktionsfel � d�r funktionsfel �r betydligt allvarligare �n sk�nhetsfel.

###Funktionsfel
Med funktionsfel avses problem som leder till att den som anv�nder den aktuella webbl�saren inte p� ett tillfredsst�llande s�tt kan ta del av den information eller utf�ra de uppgifter som webbl�sningen tillhandah�ller.

###Sk�nhetsfel
Med sk�nhetsfel avses problem som leder till att webbl�sningens visuella presentation i den aktuella webbl�saren inte �r optimal. Observera att sm�rre skillnader i presentation, s�rskilt n�r det g�ller textuppritning, �r oundvikliga n�r man j�mf�r olika webbl�sare p� olika plattformar.

##�tg�rdande av fel

###Funktionsfel
Funktionsfel skall �tg�rdas.

###Sk�nhetsfel
Sk�nhetsfel som inneb�r f�rs�mrad l�sbarhet eller tillg�nglighet *skall* �tg�rdas. �vriga sk�nhetsfel _b�r_ �tg�rdas.

##Referenser
  1.  HTML 4.01: http://www.w3.org/TR/html4/
  1.  HTML5: http://www.w3.org/TR/html5/
  1.  XHTML 1.0: http://www.w3.org/TR/xhtml1/
  1.  CSS 2.1: http://www.w3.org/TR/CSS21/
  1.  CSS 3: http://www.w3.org/Style/CSS/current-work
  1.  DOM Level 2: http://www.w3.org/DOM/DOMTR#dom2
  1.  Gecko: http://en.wikipedia.org/wiki/Gecko_%28layout_engine%29
  1.  !WebKit: http://en.wikipedia.org/wiki/WebKit
  1.  Presto: http://en.wikipedia.org/wiki/Presto_%28layout_engine%29
  1.  Trident: http://en.wikipedia.org/wiki/Trident_%28layout_engine%29
