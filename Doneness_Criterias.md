



#Doneness-kriterier, (DoD Definition of Done)
  1.  Dokumentation av projekt/user story:
    * Fullst�ndig dokumentation av det publika gr�nssnittet (Kommentarer s�ger [varf�r](http://jsolutions.se/?p=929 ). Koden s�ger hur.)
    * �vergripande systemdokumentation i wiki-form p� �ppna program. 
  1.  Implementationen skall f�lja dessa riktlinjer:
    * Parprogrammerad och/eller kodgranskad av annan part.
    * Implementera  [ RA ]  ( RA ) (Introduktion_till_RA)
    * Koden skall f�lja g�llande kodstandard som verifieras av bl.a. [checkstyle-mallen](https://github.com/Vastra-Gotalandsregionen//oppna-program/source/browse/dev-environment/checkstyle/sun_checks_vgr.xml ) och [findbugs](http://findbugs.sourceforge.net/ ).
    * Gr�nssnittet skall uppfylla de [Riktlinjer f�r gr�nssnittsprogrammering](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Riktlinjer_for_granssnittsprogrammering ). Ta g�rna hj�lp av [checklistan](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Checklista_for_kvalitetskontroll_av_granssnittskod ).
  1.  Tester
    * Enhetstester skall finnas och riktm�rket �r att 75% av koden skall t�ckas.
    * [Systemtester](http://en.wikipedia.org/wiki/System_testing ) med hj�lp av [Selenium](http://seleniumhq.org/ ) eller liknande programvara d�r det �r till�mpligt.
    * Integrationstester om till�mpligt
  1.  Om till�mpbart - g�r en release av projektet.
  1.  Uppdatera status p� user story. T.ex. Pivotaltracker.
