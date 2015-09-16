



# Anvisningar utveckling och f�rvaltning baserad p� .Net (Under omarbetning) 

Denna sida beskriver tekniker, ramverk och metodik som skall till�mpas vid utevckling och f�rvaltning baserad p� .Net inom VGR (V�stra G�talandsregionen).

# Inneh�ll 

* Anvisningar utveckling och f�rvaltning baserad p� .Net (Under omarbetning) 
* Inneh�ll 
* Bakgrund 
* Arbetss�tt 
* Arkitektur 
* Utvecklingsmilj� 
* Frameworks 
* Governance 

# Bakgrund 
  * Likartat arbetss�tt
  * Minskat personberoende
  * Likartad teknik och metodik [riktlinjer vid teknikval](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Governance#Guidelines )
  * Kunskapsspridning
  * Kvalit� byggs in fr�n grunden
  * God f�rvaltningsbarhet

# Arbetss�tt 
  * Scrum
  * [TDD](http://en.wikipedia.org/wiki/Test-driven_development ) (Test Driven Development)
  * [XP](http://en.wikipedia.org/wiki/Extreme_programming ) (eXtrem Programming) - arbetar fler �n en person p� varje uppgift via parprogrammering
  * DI (Dependency Injection) - [Unity](http://unity.codeplex.com/ )
  * Kodstandard - (konfiguration f�r varningar och konventioner i Visual Studio, kontaktperson `andreas.ostberg@vgregion.se` VGR IT)
  * [DoD](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Doneness_Criterias ) (Definition of Done)
  * CI (Continuous Integration, MSBuild konfigurerad p� byggserver)

# Arkitektur 
  * VGRs Arkitekturledning granskar, st�ttar och godk�nner (�ven vid arkitekturbeslut inom f�rvaltning, kontaktperson staffan.dahlin@vgregion.se)
  * Integrationer hanteras av ICC (Integration Competence Center, kontaktperson `lars-ake.hallberg@vgregion.se`) 
  * [GUI-guidelines](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/regler_och_riktlinjer#Gr�nssnittsutveckling )
  * F�lja definerade [Regler Riktlinjer och Rekommendationer](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/regler_och_riktlinjer ) 

# Utvecklingsmilj� 
  * Microsoft Visual Studio 2012/2013, C# 5.0
  * Microsoft Team Foundation Server 2013
  * Microsoft SQL Express (f�r integrationstest p� utvecklingsklient och byggserver) 
  * [ReSharper](http://www.jetbrains.com/resharper/ ) (kodstandard, kodkvalitet, refaktoreringsst�d, etc)

# Frameworks 
  * ASP.NET MVC 5
  * WCF (SOAP services)
  * [Unity](http://unity.codeplex.com/ ) (Dependency Injection)
  * [NHibernate](http://nhforge.org/Default.aspx ) (OR-Mappning)
  * [Rhino Mocks](http://hibernatingrhinos.com/open-source/rhino-mocks ) (mockningsramverk)
  * Visual Studio Unit Testing Framework (enhetstester)
  * [jQuery](http://jquery.com/ ) (javascript)
  * [Qunit](http://qunitjs.com/ ) (Testramverk f�r javascript)
  
# Governance 
  * Review VGRs Arkitekturledning
  * Godk�nnande VGRs Arkitekturledning
  * [SAD](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/dokument/Mall_SAD_VGR_1.0.docx ) (System Architecture Description)
  * [Governance](https://github.com/Vastra-Gotalandsregionen//oppna-program/issues/list ) av Referensarkitekturen
