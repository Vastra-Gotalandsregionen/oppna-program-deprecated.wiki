



#Doneness-kriterier, (DoD Definition of Done)
  1.  Dokumentation av projekt/user story:
    * Fullständig dokumentation av det publika gränssnittet (Kommentarer säger [varför](http://jsolutions.se/?p=929 ). Koden säger hur.)
    * Övergripande systemdokumentation i wiki-form på Öppna program. 
  1.  Implementationen skall följa dessa riktlinjer:
    * Parprogrammerad och/eller kodgranskad av annan part.
    * Implementera  [ RA ]  ( RA ) (Introduktion_till_RA)
    * Koden skall följa gällande kodstandard som verifieras av bl.a. [checkstyle-mallen](https://github.com/Vastra-Gotalandsregionen//oppna-program/source/browse/dev-environment/checkstyle/sun_checks_vgr.xml ) och [findbugs](http://findbugs.sourceforge.net/ ).
    * Gränssnittet skall uppfylla de [Riktlinjer för gränssnittsprogrammering](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Riktlinjer_for_granssnittsprogrammering ). Ta gärna hjälp av [checklistan](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Checklista_for_kvalitetskontroll_av_granssnittskod ).
  1.  Tester
    * Enhetstester skall finnas och riktmärket är att 75% av koden skall täckas.
    * [Systemtester](http://en.wikipedia.org/wiki/System_testing ) med hjälp av [Selenium](http://seleniumhq.org/ ) eller liknande programvara där det är tillämpligt.
    * Integrationstester om tillämpligt
  1.  Om tillämpbart - gör en release av projektet.
  1.  Uppdatera status på user story. T.ex. Pivotaltracker.
