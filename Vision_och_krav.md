



# Inneh�ll  


* Inneh�ll 
* Introduktion 
* Vision - "Ett f�nster mot informationen" 
* Krav 
 * �teranv�ndning p� anv�ndningsfallsniv� 
 * St�dja Vervas riktlinjer f�r web-applikationer 
 * Web-designer-friendly 
 * St�dja en �agile" utvecklingsmilj� 
 * M�jligg�ra kontroll �ver bygg -> deploy 

# Introduktion 

�ppna programs referensarkitektur baseras p� en �vergripande vision och ett antal krav. 

Visionen som ligger bakom �ppna programs RA �r baserad p� den regionala IT-strategin f�r V�stra G�talandsregionen (VGR) som i sin tur baseras p� den nationella IT-strategin f�r v�rd och omsorg. Den regionala strategin inom VGR kan sammanfattas i "Ett f�nster mot informationen". 

F�ljande krav har lett fram till �ppna programs referensarkitektur: 
  * �teranv�ndning p� anv�ndningsfallsniv�
  * St�dja Vervas riktlinjer f�r web-applikationer
  * "Web-designer-friendly": Mallar f�r dynamiska HTML-sidor ska kunna skapas och underh�llas av web-designers
  * St�dja en �agile" utvecklingsmilj�
  * M�jligg�ra kontroll �ver bygg -> deploy


# Vision - "Ett f�nster mot informationen"  

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Vision.png)
_Den t�nkta "m�l-arkitekturen" visas i denna bild._ 

Centralt finns ett antal verksamhetsst�djande funktioner/tj�nster som alla anv�nder en gemensam informationsmodell ("kanoniskt dataformat"). Underst�djande �r ett antal gemensamma, tekniska grundfunktioner som alla verksamhetsst�djande tj�nster anv�nder sig av. Plattform f�r tj�nsteorienterad integration (PTI) �r en region�vergripande "tj�nste-m�klare" som synligg�r alla regionens tj�nster via kanoniska gr�nssnitt och ansvarar f�r samverkan med nationella tj�nster.


# Krav  

## �teranv�ndning p� anv�ndningsfallsniv� 

En web-applikation skall kunna plockas samman av �teranv�ndbara _komponenter_ d�r en komponent inneh�ller allt som beh�vs f�r en dialog (best�ende av ett antal sidor). F�r att m�jligg�ra detta ska inga dialog-specifika resurser beh�va finnas web-appens WEB-INF-katalog. 


## St�dja Vervas riktlinjer f�r web-applikationer 

  * �Graceful degradation"
    * Applikationer ska fungera i �alla" webl�sare
    * Anv�ndarv�nligheten kommer d�remot minska vartefter funktionalitet i webl�saren minskar
  * Exempel
    * Applikationer m�ste fungera �ven om !JavaScript �r avslaget eller saknas
    * Applikationer m�ste fungera �ven i en gammal webl�sare


## Web-designer-friendly 

Mallar f�r dynamiska HTML-sidor ska kunna skapas och underh�llas av web-designers. En webbdesigner ska kunna arbeta i "sitt" verktyg, ex Dreamweaver. Samma k�llkodsfil ska sedan g� att editera av en javautvecklare, i en XML-editor.  

## St�dja en �agile" utvecklingsmilj� 

  * Ingen in-l�sning vid en viss utvecklingsmilj�
    * Portabla byggen
    * �Build file is master" - IDE-konfiguration och projekt genereras fr�n bygg-filerna
  * Rimliga krav p� h�rdvara
    * Det skall g� att utveckla och testa p� en normal laptop.
  * Verktygen skall finnas tillg�ngliga utan dyra licenskostnader etc
    * F�renklar d� man anv�nder sig av konsulter
  * Snabb code-test-debug-cykel
    * Utvecklartester ska inte kr�va deploy i en tung milj�, t ex !WebSphere AS eller !WebSphere Portal 

## M�jligg�ra kontroll �ver bygg -> deploy 

  * Enkel hemtagning
    * Inget beronde till utvecklingsverktyg som inte finns i huset
    * Allid veta att vi �har f�tt allt"
  * �ndringar ska kunna g�ras med texteditor och incheckning
    * Byggskript p� server som k�rs automatiskt
    * Ej beroende av enskild utvecklare eller PC
  * S�ker release-process
    * Veta vilken version vi k�r
    * Veta vad som ing�r
    * Automatiskt kunna �terskapa samma release
  * Automatiserad drifts�ttning
