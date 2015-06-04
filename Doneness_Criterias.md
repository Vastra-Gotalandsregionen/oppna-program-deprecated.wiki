#labels Phase-Implementation,Featured

#Doneness-kriterier, (DoD Definition of Done)
  1. Dokumentation av projekt/user story:
    * Fullständig dokumentation av det publika gränssnittet (Kommentarer säger [varfö](http://jsolutions.se/?p#929). Koden säger hur.)
    * Övergripande systemdokumentation i wiki-form på Öppna program. 
  1. Implementationen skall följa dessa riktlinjer:
    * Parprogrammerad och/eller kodgranskad av annan part.
    * Implementera [R](Introduktion_till_RA)
    * Koden skall följa gällande kodstandard som verifieras av bl.a. [checkstyle-malle](http://code.google.com/p/oppna-program/source/browse/dev-environment/checkstyle/sun_checks_vgr.xml) och [http://findbugs.sourceforge.net/ findbugs.md]
    * Gränssnittet skall uppfylla de [Riktlinjer för gränssnittsprogrammerin](http://code.google.com/p/oppna-program/wiki/Granssnitt_Riktlinjer_for_granssnittsprogrammering). Ta gärna hjälp av [http://code.google.com/p/oppna-program/wiki/Granssnitt_Checklista_for_kvalitetskontroll_av_granssnittskod checklistan.md]
  1. Tester
    * Enhetstester skall finnas och riktmärket är att 75% av koden skall täckas.
    * [Systemteste](http://en.wikipedia.org/wiki/System_testing) med hjälp av [http://seleniumhq.org/ Selenium.md]eller liknande programvara där det är tillämpligt.
    * Integrationstester om tillämpligt
  1. Om tillämpbart - gör en release av projektet.
  1. Uppdatera status på user story. T.ex. Pivotaltracker.
