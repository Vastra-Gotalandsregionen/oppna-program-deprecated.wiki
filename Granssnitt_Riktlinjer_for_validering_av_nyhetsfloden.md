



#Validering av nyhetsfl�den

##Sammanfattning
_Detta dokument inneh�ller riktlinjer f�r validering av uppm�rkningskod (XML) f�r nyhetsfl�den som publiceras._

_Dokumentets m�lgrupp best�r i f�rsta hand av best�llare som vill kvalitetskontrollera leveranser samt utvecklare och systemadministrat�rer som vill kontrollera att det de levererar h�ller �nskad kvalitet. Relativt goda kunskaper om gr�nssnittsprogrammering f�ruts�tts._

##Inledning
Ett mycket viktigt led i kvalitetss�kringen av all gr�nssnittsrelaterad kod som anv�nds f�r webbl�sningar �r att s�kerst�lla att den �r korrekt skriven, det vill s�ga f�ljer de specifikationer som finns och �r skriven enligt god programmeringssed. F�r nyhetsfl�den rekommenderas formatet [RSS 2.0](http://blogs.law.harvard.edu/tech/rss ), men �ven [RSS 1.0](http://web.resource.org/rss/1.0/spec ) kan anv�ndas.

F�r att g�ra det l�ttare f�r anv�ndare att prenumerera p� nyhetsfl�den b�r l�nkar till s�dana finnas i varje HTML-dokuments head-element och f�lja syntaxen f�r [RSS Autodiscovery](http://www.rssboard.org/rss-autodiscovery ).

##W3C:s tj�nst f�r validering av nyhetsfl�den
Nyhetsfl�den valideras med hj�lp av W3C:s tj�nst f�r validering av RSS och Atom (h�danefter kallad fl�desvalideraren), en gratistj�nst som finns p� http://validator.w3.org/feed/.

I fl�desvaliderarens webbaserade gr�nssnitt kan man ange vilken kod som ska valideras genom att:

  * ange en URL
  * klistra in kod i ett textf�lt

Fl�desvalideraren hanterar formaten RSS 0.90, 0.91, 0.92, 0.93, 0.94, 1.0 och 2.0 samt Atom.

##Tolkning av resultaten
F�r godk�nt resultat kr�vs att inga valideringsfel rapporteras.

Om fel rapporteras, se avsnittet "�tg�rdande av fel". �ven varningar b�r �tg�rdas.

##�tg�rdande av fel
Om fl�desvalideraren hittar problem i koden som valideras listas de p� resultatsidan som fel och/eller varningar. F�r varje fel visas vilken rad det finns p� samt m�jliga orsaker till felet. Eftersom vissa typer av fel leder till f�ljdfel �r det mest effektiva tillv�gag�ngss�ttet vid �tg�rdande av valideringsfel att b�rja med det f�rsta rapporterade felet och d�refter validera igen. Proceduren upprepas tills inga fel �terst�r.

##Referenser
  1.  RSS 2.0: http://blogs.law.harvard.edu/tech/rss
  1.  RSS 1.0: http://web.resource.org/rss/1.0/spec
  1.  RSS Autodiscovery: http://www.rssboard.org/rss-autodiscovery
  1.  W3C Feed Validation Service: http://validator.w3.org/feed/
