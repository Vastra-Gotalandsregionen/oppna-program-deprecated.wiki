


#Riktlinjer f�r `SharePoint`utveckling
Oavsett om en `SharePoint`installation skall vare "`SharePoint` on premise" eller "`SharePoint` online" s� skall nedanst�ende riktlinjer f�ljas f�r att p� b�sta s�tt 
f�lja Micosofts strategi f�r `SharePoint` som �r v�ldigt tydlig: "Cloud First".<br> All utveckling f�r VGR som �r baserad p� `SharePoint` skall utf�ras p� ett s�dant s�tt att 
den �r "Cloud Ready". Detta betyder bland annat att all utveckling p� och anpassning av `Sharepoint` skall ske p� ett s�dant s�tt att installationen enkelt skall kunna flyttas till en `SharePoint` Online hosting om s� �nskas.

* Avsteg fr�n nedanst�ende riktlinjer skall godk�nnas av VGR arkitekturledning* (kontaktpersoner: `staffan.dahlin@vgregion.se, hans.gyllensten@vgregion.se`)

  1. 	Anv�nd: Utveckling skall ske i enlighet med [App Model for SharePoint](http://msdn.microsoft.com/en-us/library/office/fp179930(v=office.15).aspx ) och CSOM (Client Side Object Model) 
  1. 	Undvik: Custom Master Pages 
    * Anv�nd teman och custom CSS f�r anpassning och branding 
  1. 	Anv�nd inte: Full Trust Code (FTC aka Farm Solutions) 
    * Ej supportat i `SharePoint` Online eller PLA (Product Line Architecture) 
  1. 	Anv�nd inte: Sandbox Solutions inneh�llande kod 
    * Detta �r inte rekommenderat i `SharePoint` Online eller PLA
  1. 	Undvik: Sandbox solutions inneh�llande deklarativa element 
    * �verv�g CAM (Cloud App Model) f�r att provisionera artefakter.
  1. 	Anv�nd inte: Web templates 
    * Web templates kan ha sidoeffekter vid uppgradering av standardmallarna i `SharePoint`. 
  1. 	Anv�nd inte: Site Definitions 
    * Site Definitions st�ds inte i `SharePoint` Online eller PLA
  1. 	Anv�nd inte: Egenutvecklade `WebParts` med server side kod 
    * Det �r inte m�jligt att installera egenutvecklade Web Parts med server side programkod i `SharePoint` online eller PLA
    * Det �r dock m�jligt att anv�nda och konfigurera de Web Parts som kommer bundlade med `SharePoint`
    * Ett alternativ �r att anv�nda App parts eller Java script p� klienten som anropar en server side tj�nst.
  1. 	Anv�nd: Designm�nster och komponenter utvecklade inom Office Dev Patterns and Practices (http://aka.ms/officedevpnp) 
    * Dessa �r granskade och godk�nda av produktgruppen inom Microsoft
	
<br>Relaterade l�nkar:
    * [://channel9.msdn.com/Events/TechEd/Europe/2014/DEV-B308 TechEd 2014 Transforming your `SharePoint` Full Trust Code to the `SharePoint` App Model](https)
	
	

