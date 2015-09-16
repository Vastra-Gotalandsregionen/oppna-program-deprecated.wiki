


#Riktlinjer för `SharePoint`utveckling
Oavsett om en `SharePoint`installation skall vare "`SharePoint` on premise" eller "`SharePoint` online" så skall nedanstående riktlinjer följas för att på bästa sätt 
följa Micosofts strategi för `SharePoint` som är väldigt tydlig: "Cloud First".<br> All utveckling för VGR som är baserad på `SharePoint` skall utföras på ett sådant sätt att 
den är "Cloud Ready". Detta betyder bland annat att all utveckling på och anpassning av `Sharepoint` skall ske på ett sådant sätt att installationen enkelt skall kunna flyttas till en `SharePoint` Online hosting om så önskas.

* Avsteg från nedanstående riktlinjer skall godkännas av VGR arkitekturledning* (kontaktpersoner: `staffan.dahlin@vgregion.se, hans.gyllensten@vgregion.se`)

  1. 	Använd: Utveckling skall ske i enlighet med [App Model for SharePoint](http://msdn.microsoft.com/en-us/library/office/fp179930(v=office.15).aspx ) och CSOM (Client Side Object Model) 
  1. 	Undvik: Custom Master Pages 
    * Använd teman och custom CSS för anpassning och branding 
  1. 	Använd inte: Full Trust Code (FTC aka Farm Solutions) 
    * Ej supportat i `SharePoint` Online eller PLA (Product Line Architecture) 
  1. 	Använd inte: Sandbox Solutions innehållande kod 
    * Detta är inte rekommenderat i `SharePoint` Online eller PLA
  1. 	Undvik: Sandbox solutions innehållande deklarativa element 
    * Överväg CAM (Cloud App Model) för att provisionera artefakter.
  1. 	Använd inte: Web templates 
    * Web templates kan ha sidoeffekter vid uppgradering av standardmallarna i `SharePoint`. 
  1. 	Använd inte: Site Definitions 
    * Site Definitions stöds inte i `SharePoint` Online eller PLA
  1. 	Använd inte: Egenutvecklade `WebParts` med server side kod 
    * Det är inte möjligt att installera egenutvecklade Web Parts med server side programkod i `SharePoint` online eller PLA
    * Det är dock möjligt att använda och konfigurera de Web Parts som kommer bundlade med `SharePoint`
    * Ett alternativ är att använda App parts eller Java script på klienten som anropar en server side tjänst.
  1. 	Använd: Designmönster och komponenter utvecklade inom Office Dev Patterns and Practices (http://aka.ms/officedevpnp) 
    * Dessa är granskade och godkända av produktgruppen inom Microsoft
	
<br>Relaterade länkar:
    * [://channel9.msdn.com/Events/TechEd/Europe/2014/DEV-B308 TechEd 2014 Transforming your `SharePoint` Full Trust Code to the `SharePoint` App Model](https)
	
	

