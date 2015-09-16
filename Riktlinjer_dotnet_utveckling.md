



# Anvisningar utveckling och förvaltning baserad på .Net (Under omarbetning) 

Denna sida beskriver tekniker, ramverk och metodik som skall tillämpas vid utevckling och förvaltning baserad på .Net inom VGR (Västra Götalandsregionen).

# Innehåll 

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
  * Likartad teknik och metodik [riktlinjer vid teknikval](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Governance#Guidelines )
  * Kunskapsspridning
  * Kvalité byggs in från grunden
  * God förvaltningsbarhet

# Arbetssätt 
  * Scrum
  * [TDD](http://en.wikipedia.org/wiki/Test-driven_development ) (Test Driven Development)
  * [XP](http://en.wikipedia.org/wiki/Extreme_programming ) (eXtrem Programming) - arbetar fler än en person på varje uppgift via parprogrammering
  * DI (Dependency Injection) - [Unity](http://unity.codeplex.com/ )
  * Kodstandard - (konfiguration för varningar och konventioner i Visual Studio, kontaktperson `andreas.ostberg@vgregion.se` VGR IT)
  * [DoD](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Doneness_Criterias ) (Definition of Done)
  * CI (Continuous Integration, MSBuild konfigurerad på byggserver)

# Arkitektur 
  * VGRs Arkitekturledning granskar, stöttar och godkänner (även vid arkitekturbeslut inom förvaltning, kontaktperson staffan.dahlin@vgregion.se)
  * Integrationer hanteras av ICC (Integration Competence Center, kontaktperson `lars-ake.hallberg@vgregion.se`) 
  * [GUI-guidelines](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/regler_och_riktlinjer#Gränssnittsutveckling )
  * Följa definerade [Regler Riktlinjer och Rekommendationer](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/regler_och_riktlinjer ) 

# Utvecklingsmiljö 
  * Microsoft Visual Studio 2012/2013, C# 5.0
  * Microsoft Team Foundation Server 2013
  * Microsoft SQL Express (för integrationstest på utvecklingsklient och byggserver) 
  * [ReSharper](http://www.jetbrains.com/resharper/ ) (kodstandard, kodkvalitet, refaktoreringsstöd, etc)

# Frameworks 
  * ASP.NET MVC 5
  * WCF (SOAP services)
  * [Unity](http://unity.codeplex.com/ ) (Dependency Injection)
  * [NHibernate](http://nhforge.org/Default.aspx ) (OR-Mappning)
  * [Rhino Mocks](http://hibernatingrhinos.com/open-source/rhino-mocks ) (mockningsramverk)
  * Visual Studio Unit Testing Framework (enhetstester)
  * [jQuery](http://jquery.com/ ) (javascript)
  * [Qunit](http://qunitjs.com/ ) (Testramverk för javascript)
  
# Governance 
  * Review VGRs Arkitekturledning
  * Godkännande VGRs Arkitekturledning
  * [SAD](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/dokument/Mall_SAD_VGR_1.0.docx ) (System Architecture Description)
  * [Governance](https://github.com/Vastra-Gotalandsregionen//oppna-program/issues/list ) av Referensarkitekturen
