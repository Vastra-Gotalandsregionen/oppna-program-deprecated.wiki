# Rekommendation för apputveckling via webbteknik (utkast 2012)



# Introduktion 
I och med trenden att bygga mobila appar (så kallade "native appar") med hjälp av webbteknik påbörjar vi denna rekommendation.
Detta är att betrakta som ett utkast än så länge.

# Rekommendation för apputveckling 
## Utveckla appen med hjälp av Apache Cordova - inte en "native app" per plattform 
Detta innebär att man gör en mobil webbapplikation som med relativt enkla medel kan konverteras till vanliga mobilappar för Iphone, Ipad, Android, Windows Phone mfl.

På detta sätt kan man även ha en välfungerande mobil webbplats som komplement för de som inte vill eller orkar ladda hem appen.
Så länge man inte gör något avancerat ser inte användaren någon direkt skillnad, dock är det strategiskt och praktiskt att ha en gemensam grund för de 2-3 största mobilplattformarna.

Cordova: [apache.org/cordova/](http://incubator.apache.org/cordova/ )

## Använd jQuery Mobile för funktionalitet, formgivning och designtema 
[VGR:s designrekommendationer ordar för jQuery för utökad funktionalitet](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Riktlinjer_for_JavaScript ) på webben. [jQuery Mobile](http://jquerymobile.com/ ) är baserat på jQuery och bidrar med ett mobil- och touchvänligt gränssnitt och funktion.

## Lägg inte in information direkt i appen, hämta och synkronisera från extern tjänst 
Om det med regelbundenhet tillkommer information/artiklar ska denna hämtas dynamiskt. För att man inte ska vara tvungen att ladda ner en ny version av appen är det att föredra att telefonen kollar om den har aktuell information när appen startas. Om ny information finns laddas den hem.

Denna tjänst bör inte ha en direktkoppling till något verksamhetssystem så att störningar hos oss kan ske.
Någon form av mellanlagring är att rekommendera.

Här är det viktigt att jobba med komprimering av textbaserad information och att bilder är optimerade för den aktuella skärmstorleken, annars kan det bli onödig kostnad och väntan för användaren.

[Riktlinjen för prestandaoptimering har en del tips](https://github.com/Vastra-Gotalandsregionen/oppna-program/blob/gh-pages/deprecated/Riktlinjer_for_webboptimering.md ).

[Se exempel på sådan tjänst](https://github.com/Vastra-Gotalandsregionen/oppna-program-account-activation/wiki/OverviewService )

## Publicera apparna via de VGR-gemensamma profilerna vi har på IT-strategiska hos Apples App Store, Android Market etc. 
VGR har redan konto på Apples App Store och kommer skaffa på de andra. Om er app ska vara publikt tillgänglig bör ni lansera den under det gemensamma kontot så att någon mer än verksamheten självt som är medveten om att den finns.

Detta tar även bort eventuell administration och extra kostnader för egna konton. IT-strategiska enheten har en så kallad provisioning-fil till utvecklarna när det är dags för leverans.

## Allt som utvecklats ska publiceras öppet på nätet 
Då vi är skattefinansierade är det enda rätta att dela med oss av det vi använder skattepengarna till. Därför bör all källkod och annan dokumentation publiceras under så fri licens som möjligt på [Öppna Program](https://github.com/Vastra-Gotalandsregionen//oppna-program/ ).

För att få eget projekt där kan man kontakta Hans Gyllensten (073-026 52 77) på VGR IT.

## Övrigt 
Se till att om möjligt bygga vidare och återanvända den kod vi redan har. Kodexempel kommer under tidiga våren 2012 att finnas exempelvis på nedan projekt:
![](https://github.com/Vastra-Gotalandsregionen//oppna-program-hsatools-html5app/)

## Externa källor
  * [ReadWriteWeb om att hybrid-utveckling är kostnadseffektivare än native-appar](http://www.readwriteweb.com/mobile/2012/01/hybrid-html5-apps-are-more-les.php )
