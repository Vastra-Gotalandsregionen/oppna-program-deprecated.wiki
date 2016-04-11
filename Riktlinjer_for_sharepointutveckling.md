#Riktlinjer för SharePointutveckling

##Introduktion
###Målgrupp

Dessa riktlinjer riktar sig primärt till utvecklare, arkitekter och projektledare som arbetar med etablering av IT-lösningar baserade på SharePoint där utvecklings- drifts- och/eller förvaltningsansvar kommer att tas av VGR.

###Uppdatering av dessa riktlinjer

De riktlinjer och principer som beskrivs på denna sida är under ständig utvärdering och utveckling, och kommer att uppdateras löpande om och när behov finns.

###Avsteg från dessa riktlinjer

Eventuella avsteg från nedanstående riktlinjer skall godkännas av VGR arkitekturledning, kontaktpersoner:
<ul>
        <li>
		Staffan Dahlin <a href="mailto:staffan.dahlin@vgregion.se">staffan.dahlin@vgregion.se</a>
        </li>
        <li>
  		Hans Gyllensten <a href="mailto:hans.gyllensten@vgregion.se">hans.gyllensten@vgregion.se</a>
        </li>
</ul>


##Tekniska Riktlinjer
###Övergripande Principer

De övergripande styrande principer som gäller som utgångspunkt för alla SharePoint-baserade lösningar som tas fram för eller inom VGR är som följer:

####1. Cloud First

* **Princip:**  
All utveckling på SharePoint-plattformen för VGR skall utföras på ett sådant sätt att den är ”Cloud Ready” oavsett om  lösningen skall etableras på SharePoint on premises eller på Office 365/SharePoint Online.

* **Anledning:**  
Molnkompatibla lösningar är enkla att installera, förvalta och vid behov flytta mellan olika typer av SharePoint-installationer, och är inte lika känsliga för uppgraderingar av SharePoint-plattformen.

* **Innebörd:**  
All utveckling av applikationer för och anpassning av SharePoint skall ske på ett sådant sätt att lösningen vid behov kan flyttas till SharePoint Online. 

####2. Baseline mot SharePoint Online och PLA

* **Princip:**  
VGRs riktlinjer är framtagna med SharePoint Online och Microsofts PLA som baseline.  
För mer information, se [Product Line Architecture](http://blogs.technet.com/b/pla/archive/2013/04/09/introducing-the-microsoft-product-line-architecture.aspx).

* **Anledning:**  
SharePoint Online är optimerad stabil drift och maximal portabilitet och återanvändbarhet hos applikationer som utvecklas för plattformen.  Microsoft PLA är ett arkitekturellt ramverk för att skapa en konsekvent, återanvändningsbar och förvaltningsbar driftsmiljö.  Genom att utveckla mot dessa målarkitekturer, säkerställs att den utvecklade applikationen kan fungera i sådana miljöer.

* **Innebörd:**  
SharePoint-baserade applikationer och lösningar skall utformas på ett sådant sätt att lösningen vid behov kan flyttas till SharePoint Online. En bra fråga att ställa sig är ”skulle detta fungera på SharePoint Online?”.  Är svaret ”nej” så behöver man med största sannolikhet ett avsteg från riktlinjerna vilket i sin tur kräver godkönnande av VGRs arkitekturledning (se ovan).

####3. Senaste stabila version

* **Priincip:**  
Alla nya SharePoint-instanser som etableras on premises baseras uteslutande på den senaste stabila versionen av SharePoint Server medan befintliga instanser uppgraderas löpande. 

* **Anledning:**  
Progressiv uppgradering av plattformen ger en harmoniserad och mer effektiv drifts- och supportmiljö samt tillåter att plattformen hålls uppdaterad med de senaste säkerhets- och buggfixarna. 

* **Innebörd:**  
Applikationer utvecklade för plattformen skall utformas så att de är versionsagnostiska och påverkas minimalt eller inte alls av en plattformsuppgradering.  Detta görs på bästa sätt genom att använda utvecklingsmodellen Apps for SharePoint.

####4. Minimal Anpassning

* **Princip:**  
Anpassningar av SharePoint skall hållas till ett minimum och begränsas till vad som kan göras via plattformens eget konfigurationsgränssnitt eller genom app-komponenter som baseras på Apps for SharePoint-modellen.

* **Anledning:**  
En SharePoint-instans som inte anpassats genom egen kod eller avvikande serverkonfiguration ger enklare drift och förvaltning, och kan uppgaderas utan större påverkan på de applikationer och lösningar som använder den.

* **Innebörd:**  
SharePoint-baserade applikationer och lösningar ska använda utvecklingsmodellen Apps for SharePoint för egenutvecklade applikationskomponenter.

### Riktlinjer för Utveckling

####Använd:

1. **SharePoint Add-ins (tidigare Apps for SharePoint)**  
Utveckling skall ske i enlighet med SharePoints Add-in modell och CSOM (Client Side Object Model).  
För mer information, se:  
[Overview of SharePoint Add-ins](https://msdn.microsoft.com/en-us/library/office/fp179930.aspx).  
[Package and publish High trust Add-ins](https://msdn.microsoft.com/en-us/library/office/jj860570.aspx).  
>Notera att följande begränsningar finns i den delade OnPrem-miljön:  
> - Miljön stöder enbart Provider-hosted Add-ins (PHA). 
> - Miljön stöder inte server-side CSOM APIer hos externa PHA backends.
> - Miljön tillåter enbart "high trust" add-ins i produktionsmiljön.  

1. **Designmönster från Office Dev Patterns and Practices (PnP)**  
Använd designmönster och komponenter baserade på exempel från Office 365 Dev Patterns and Practices (PnP).  
För mer information, se [Office Dev Center – Patterns and Practices](http://dev.office.com/patterns-and-practices).

####Använd INTE:

1. **Full trust code (FTC) / Farm solutions**  
Detta stöds inte av SharePoint Online eller i PLA (Product Line Architecture).

1. **Sandbox Solutions innehållande kod**  
Denna modell rekommenderas inte för anpassningar i SharePoint Online eller i PLA (Product Line Architecture).

1. **Web Templates**  
Web templates kan ha sidoeffekter vid uppgradering av standardmallarna i SharePoint.

1. **Site Definitions**  
Site definitions stöds inte av SharePoint Online eller i PLA (Product Line Architecture).

1. **Egenutvecklade WebParts med server-side kod**  
Det är inte möjligt att installera egenutvecklade WebParts med server-side programkod i SharePoint Online eller i PLA (Product Line Architecture). Det är dock möjligt att använda och konfigurera de Web Parts som kommer bundlade med SharePoint.  
Ett alternativ är att använda App Parts eller JavaScript på klienten som anropar en server-side tjänst.  

####Undvik:

1. **Sandbox Solutions innehållande deklarativa element**  
Överväg istället Cloud App Model (CAM) för att provisionera artefakter.

1. **Custom Master Pages**  
Använd istället teman och custom CSS för branding och anpassning av användargränssnittet.  
För mer information, se:  
[Thoughts on use of custom master pages](http://www.sharepointnutsandbolts.com/2015/01/custom-master-pages-and-web-templates-in-office-365--thoughts.html)  
[Adding Custom Branding to SharePoint Online and Office 365](https://www.degdigital.com/insights/dos-and-donts-for-creating-custom-sharepoint-online-designs/)  
[To Brand or Not To Brand, that is the SharePoint Online question.](http://blog.sharepointexperience.com/2015/01/to-brand-or-not-to-brand/)  

##Typ av SharePoint-instanser

SharePoint-baserade lösningar för vilka VGR IT ansvarar för den tekniska förvaltningen (d.v.s. provisionering, driftsättning, löpande övervakning, underhåll och support) kan grovt delas in i följande kategorier:

1. **Dedicerad OnPrem (egen farm)**
  + Plattform: _SharePoint Server 2013 (iii) eller senare._
  + Utvecklingsmodell: _Apps for SharePoint & "Legacy"_
  + Provisionering: _Långsam (veckor)_
  + Kostnad: _Hög_

1. **Delad OnPrem (autentisering med SAML)**
  + Plattform: _SharePoint Server 2013 eller senare._
  + Utvecklingsmodell: _Apps for SharePoint (se notering i riktlinjer ovan)_
  + Provisionering: _Snabb (dagar)_
  + Kostnad: _Låg_

1. **Delad OnPrem (autentisering med Kerberos/Windows Authentication)**
  + Plattform: _SharePoint Server 2013 eller senare._
  + Utvecklingsmodell: _Apps for SharePoint (se notering i riktlinjer ovan)_
  + Provisionering: _Snabb (dagar)_
  + Kostnad: _Låg_

1. **Online**  
_SharePoint Online har ännu inte gjorts tillgänglig för användning eller beställning inom VGR IT. Förslag till lösningar baserade på denna typ av instans ska tas upp och diskuteras med VGRs arkitekturledning innan driftsform bestäms._
>  + Plattform: _Office 365/SharePoint Online._
>  + Utvecklingsmodell: _Apps for SharePoint_
>  + Provisionering: _Snabbast (timmar)_
>  + Kostnad: _Låg_

1. **Foundation OnPrem**
_SharePoint Foundation 2013 är sannolikt den sista gratis-/foundation-versionen av SharePoint och tillåts enbart om den ingår som del i specifik applikation. Förslag till lösningar baserade på denna typ av instans måste även inkludera en road map/livscykelhantering för SharePoint-komponenten samt tas upp i och diskuteras med VGRs arkitekturledning._
>  + Plattform: _SharePoint Foundation 2013 SP1._
>  + Utvecklingsmodell: _"Legacy"_
>  + Provisionering: _Långsam (veckor)_
>  + Kostnad: _Medel_

**Notiser:**  
  1. _"Legacy" innebär strategiskt deprecerade modeller för utveckling av applikationer på SharePoint-plattformen d.v.s. alla modeller där egenutvecklad eller tredjepartskod måste installeras på SharePoint-servern._

  1. _Provisionering och kostnad inkluderas för att illustrera en viktig dimension. Dock måste många andra parametrar beaktas för att avgöra vilken instanstyp som är bäst lämpad för en given lösning._

  1. _Nya SharePoint-instanser etableras på den senaste versionen av SharePoint on premises som certifierats av VGR IT för drift. Befintliga instanser uppdateras till senaste version i samråd med lösningens förvaltare._

###Relaterade länkar:
[Transforming your SharePoint Full Trust Code to the SharePoint App Model](http://channel9.msdn.com/Events/TechEd/Europe/2014/DEV-B308)  

[SharePoint Add-ins](https://msdn.microsoft.com/en-us/library/office/fp179930.aspx)  

[Package and publish High trust Add-ins](https://msdn.microsoft.com/en-us/library/office/jj860570.aspx).  

[Office 365 Dev Patterns & Practicies (PnP)](http://dev.office.com/patterns-and-practices)  

[Microsoft Product Line Architecture](http://blogs.technet.com/b/pla/archive/2013/04/09/introducing-the-microsoft-product-line-architecture.aspx)  

[Thoughts on use of custom master pages](http://www.sharepointnutsandbolts.com/2015/01/custom-master-pages-and-web-templates-in-office-365--thoughts.html)  

[Adding Custom Branding to SharePoint Online and Office 365](https://www.degdigital.com/insights/dos-and-donts-for-creating-custom-sharepoint-online-designs/)  

[To Brand or Not To Brand, that is the SharePoint Online question.](http://blog.sharepointexperience.com/2015/01/to-brand-or-not-to-brand/)  
