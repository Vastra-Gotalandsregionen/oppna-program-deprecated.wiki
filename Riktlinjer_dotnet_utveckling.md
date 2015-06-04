#labels Featured,DotNet

# Anvisningar utveckling och förvaltning baserad på .Net (Under omarbetning) 

Denna sida beskriver tekniker, ramverk och metodik som skall tillämpas vid utevckling och förvaltning baserad på .Net inom VGR (Västra Götalandsregionen).

# Innehåll 
 * labels Featured,DotNet
 * Anvisningar utveckling och förvaltning baserad på .Net (Under omarbetning)
 * Innehåll
 * Bakgrund
 * Arbetssätt
 * Arkitektur
 * Utvecklingsmiljö
 * Frameworks
 * Governance


# Bakgrund 
  * Likartat arbetssätt
  * Minskat personberoende
  * Likartad teknik och metodik [riktlinjer vid teknikva](http://code.google.com/p/oppna-program/wiki/Governance#Guidelines)
  * Kunskapsspridning
  * Kvalité byggs in från grunden
  * God förvaltningsbarhet

# Arbetssätt 
  * Scrum
  * [TD](http://en.wikipedia.org/wiki/Test-driven_development) (Test Driven Development)
  * [X](http://en.wikipedia.org/wiki/Extreme_programming) (eXtrem Programming) - arbetar fler än en person på varje uppgift via parprogrammering
  * DI (Dependency Injection) - [Unit](http://unity.codeplex.com/)
  * Kodstandard - (konfiguration för varningar och konventioner i Visual Studio, kontaktperson `andreas.ostberg@vgregion.se` VGR IT)
  * [Do](http://code.google.com/p/oppna-program/wiki/Doneness_Criterias) (Definition of Done)
  * CI (Continuous Integration, MSBuild konfigurerad på byggserver)

# Arkitektur 
  * VGRs Arkitekturledning granskar, stöttar och godkänner (även vid arkitekturbeslut inom förvaltning, kontaktperson staffan.dahlin@vgregion.se)
  * Integrationer hanteras av ICC (Integration Competence Center, kontaktperson `lars-ake.hallberg@vgregion.se`) 
  * [GUI-guideline](http://code.google.com/p/oppna-program/wiki/regler_och_riktlinjer#Gränssnittsutveckling)
  * Följa definerade [Regler Riktlinjer och Rekommendatione](http://code.google.com/p/oppna-program/wiki/regler_och_riktlinjer) 

# Utvecklingsmiljö 
  * Microsoft Visual Studio 2012/2013, C# 5.0
  * Microsoft Team Foundation Server 2013
  * Microsoft SQL Express (för integrationstest på utvecklingsklient och byggserver) 
  * [ReSharpe](http://www.jetbrains.com/resharper/) (kodstandard, kodkvalitet, refaktoreringsstöd, etc)

# Frameworks 
  * ASP.NET MVC 5
  * WCF (SOAP services)
  * [Unit](http://unity.codeplex.com/) (Dependency Injection)
  * [NHibernat](http://nhforge.org/Default.aspx) (OR-Mappning)
  * [Rhino Mock](http://hibernatingrhinos.com/open-source/rhino-mocks) (mockningsramverk)
  * Visual Studio Unit Testing Framework (enhetstester)
  * [jQuer](http://jquery.com/) (javascript)
  * [Quni](http://qunitjs.com/) (Testramverk för javascript)
  
# Governance 
  * Review VGRs Arkitekturledning
  * Godkännande VGRs Arkitekturledning
  * [SA](/dokument/Mall_SAD_VGR_1.0.docx) (System Architecture Description)
  * [Governanc](http://code.google.com/p/oppna-program/issues/list) av Referensarkitekturen
