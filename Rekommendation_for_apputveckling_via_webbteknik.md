



# Introduktion 
I och med trenden att bygga mobila appar (s� kallade "native appar") med hj�lp av webbteknik p�b�rjar vi denna rekommendation.
Detta �r att betrakta som ett utkast �n s� l�nge.

# Rekommendation f�r apputveckling 
## Utveckla appen med hj�lp av Apache Cordova - inte en "native app" per plattform 
Detta inneb�r att man g�r en mobil webbapplikation som med relativt enkla medel kan konverteras till vanliga mobilappar f�r Iphone, Ipad, Android, Windows Phone mfl.

P� detta s�tt kan man �ven ha en v�lfungerande mobil webbplats som komplement f�r de som inte vill eller orkar ladda hem appen.
S� l�nge man inte g�r n�got avancerat ser inte anv�ndaren n�gon direkt skillnad, dock �r det strategiskt och praktiskt att ha en gemensam grund f�r de 2-3 st�rsta mobilplattformarna.

Cordova: [apache.org/cordova/](http://incubator.apache.org/cordova/ )

## Anv�nd jQuery Mobile f�r funktionalitet, formgivning och designtema 
[VGR:s designrekommendationer ordar f�r jQuery f�r ut�kad funktionalitet](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Riktlinjer_for_JavaScript ) p� webben. [jQuery Mobile](http://jquerymobile.com/ ) �r baserat p� jQuery och bidrar med ett mobil- och touchv�nligt gr�nssnitt och funktion.

## L�gg inte in information direkt i appen, h�mta och synkronisera fr�n extern tj�nst 
Om det med regelbundenhet tillkommer information/artiklar ska denna h�mtas dynamiskt. F�r att man inte ska vara tvungen att ladda ner en ny version av appen �r det att f�redra att telefonen kollar om den har aktuell information n�r appen startas. Om ny information finns laddas den hem.

Denna tj�nst b�r inte ha en direktkoppling till n�got verksamhetssystem s� att st�rningar hos oss kan ske.
N�gon form av mellanlagring �r att rekommendera.

H�r �r det viktigt att jobba med komprimering av textbaserad information och att bilder �r optimerade f�r den aktuella sk�rmstorleken, annars kan det bli on�dig kostnad och v�ntan f�r anv�ndaren.

[Riktlinjen f�r prestandaoptimering har en del tips](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Riktlinjer_for_webboptimering ).

[Se exempel p� s�dan tj�nst](https://github.com/Vastra-Gotalandsregionen/oppna-program-account-activation/wiki/OverviewService )

## Publicera apparna via de VGR-gemensamma profilerna vi har p� IT-strategiska hos Apples App Store, Android Market etc. 
VGR har redan konto p� Apples App Store och kommer skaffa p� de andra. Om er app ska vara publikt tillg�nglig b�r ni lansera den under det gemensamma kontot s� att n�gon mer �n verksamheten sj�lvt som �r medveten om att den finns.

Detta tar �ven bort eventuell administration och extra kostnader f�r egna konton. IT-strategiska enheten har en s� kallad provisioning-fil till utvecklarna n�r det �r dags f�r leverans.

## Allt som utvecklats ska publiceras �ppet p� n�tet 
D� vi �r skattefinansierade �r det enda r�tta att dela med oss av det vi anv�nder skattepengarna till. D�rf�r b�r all k�llkod och annan dokumentation publiceras under s� fri licens som m�jligt p� [�ppna Program](https://github.com/Vastra-Gotalandsregionen//oppna-program/ ).

F�r att f� eget projekt d�r kan man kontakta Hans Gyllensten (073-026 52 77) p� VGR IT.

## �vrigt 
Se till att om m�jligt bygga vidare och �teranv�nda den kod vi redan har. Kodexempel kommer under tidiga v�ren 2012 att finnas exempelvis p� nedan projekt:
![](https://github.com/Vastra-Gotalandsregionen//oppna-program-hsatools-html5app/)

## Externa k�llor
  * [ReadWriteWeb om att hybrid-utveckling �r kostnadseffektivare �n native-appar](http://www.readwriteweb.com/mobile/2012/01/hybrid-html5-apps-are-more-les.php )
