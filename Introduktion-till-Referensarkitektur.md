


# Innehåll 

* Innehåll 
* Introduktion 
* Referensarkitekturens syfte 
* Vad är en referensarkitektur? 
* Referensarkitekturens indelning 
* Läsanvisning 
 * Logisk arkitektur 
 * Teknisk arkitektur 
 * För utvecklare av referensarkitekturen 
* Fullständig dokumentlista 
# Introduktion 
	
Denna sida ska ge en snabb introduktion till referensarkitekturen (förkortad RA) och den dokumentation och exempel som finns.
Främst görs det i form av läsanvisningar och hänvisning till kodexempel.
# Referensarkitekturens syfte 
Det övergripande syftet med att ha en referensarkitektur är att styra alla projekt mot en gemensam arkitektur. Fördelarna med detta är många:

  * Projektekonomi
    * Generellt: Korta projekttiden
    * Minska tiden för uppsättning av projektets infrastruktur
    * Minska mängden "teknisk forskning" i projekten
    * Etc.
  * IT-ekonomi
    * Ökad livslängd på utvecklade system
    * Flexibelt nyttjande av personal/konsulter
    * Minskade utbildningskostnader
  * Verksamhetsnytta
    * Välintegrerade grundfunktioner tvärs system, t ex inloggning
  * Nå tydlighet i arkitekturarbetet
    * Kraven på arkitektur är kända för projekten

# Vad är en referensarkitektur? 

En referensarkitektur är en abstrakt arkitektur som används som en mall för att skapa konkreta arkitekturer. Referensarkitekturen innehåller principer och guidelines som bestämmer hur system skall designas.

Motivet för referensarkitekturen är vanligtvis en övergripande vision och ett antal krav. Se  [ Vision_och_krav ]  ( Vision_och_krav )  för en genomgång av den vision och de konkreta krav som ligger bakom öppna programs referensarkitektur.

Öppna programs referensarkitektur består av följande delar:

  * En logisk arkitektur understödd av ett antal _referensmodeller_
    * Referensmodellerna definierar de termer och begrepp som används då vi diskuterar arkitektur, t ex vad innebär begreppen "system" och "komponent" och hur relaterar de till varandra?
    * En mer konkret _teknisk arkitektur_, innehållande principer och riktlinjer för hur de logiska referesmodellerna konkret skall implementeras:
    * Övergripande principer som bestämmer hur system skall designas för att uppfylla visionen
    * Konkreta regelverk/anvisningar som hjälper projekten att uppfylla principerna
    * Exempelapplikationer och Proof of Concepts (PoC)
    * Ramverkskod, verktyg för kodgenerering etc


# Referensarkitekturens indelning 
Referensarktekturen består av den överordnade logiska modellen (_referensmodellen_) samt den implementationsnära _tekniska arkitekturen_, som beskriver hur referensarkitekturen skall realiseras.

Till den tekniska arkitekturen hör även dokumentation för systemutvecklingsstöd som inte direkt har med arkitektur att göra men som stödjer den. I den tekniska arkitekturen ingår även referensapplikationer och andra kodexempel.

# Läsanvisning 

Presentationen [Referensarkitektur_översikt.ppt](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Introduktion/Referensarkitektur_oversikt.ppt ) ger en bra överblick över hela referensarkitekturen och kan därmed vara lämplig att börja med.

Sedan rekommenderas att först läsa igenom de delar som beskriver den logiska arkitekturen inkl referens-modellerna för att få en konceptuell förståelse.

## Logisk arkitektur 
Den logiska arkitekturen inklusive referensmodellerna beskrivs på sidan  [ Logisk_arkitektur ]  ( Logisk_arkitektur ) .

## Teknisk arkitektur 
En inledande introduktion finns på sidan  [ Teknisk_arkitektur ]  ( Teknisk_arkitektur ) . Detaljerade anvisningar finns sedan inom ett antal områden, se nedan eller  [ Teknisk_arkitektur ]  ( Teknisk_arkitektur )  för en länklista. För kodexempel hänvisas till referensapplikation(erna) samt övriga kodexempel (PoC) för specifika aspekter (t ex versionering av webservices). En översikt över vilka kodexempel som finns ges på introduktionssidan.

## För utvecklare av referensarkitekturen 

Nya utvecklare i referensarkitekturprojektet (eller de som är intresserade av själva referensarkitekturens källkod, i form av ramverkskod etc) hänvisar vi till sidan  [ Introduktion_for_RA_committers ]  ( Introduktion_for_RA_committers ) .

# Fullständig dokumentlista 

Följande wikisidor och dokument finns inom referensarkitekturen:

  *  [ Referensarkitekturprojektet ]  ( Referensarkitekturprojektet ) (för)(Todo-lista)(Todo_RA) - Utestående punkter och förbättringar.
  *  [ Referensarkitekturprojektet ]  ( Referensarkitekturprojektet ) (i)(committers)(för)(Introduktion)(Introduktion_for_RA_committers) - Här beskrivs kortfattat hur man hittar i de olika projekt som utgör källkoden för själva referensarkitekturen, inkl ramverkskod och maven plugin etc.
  * [Referensarkitektur_översikt.ppt](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Introduktion/Referensarkitektur_oversikt.ppt ) - Övergripande presentation över hela RA.
  *  [ krav ]  ( krav ) (och)(Vision)(Vision_och_krav) - Vision för och krav på referensarkitekturen
  * Kravhantering
    * [Gemensamma_Icke-funktionella_krav_upphandling_av_systemstod.docx](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Kravhantering/Upphandling/Gemensamma_krav/Gemensamma_Icke-funktionella_krav_upphandling_av_systemstod.docx ) - Dokumentet är tänkt att samla gemensamma, icke-funktionella krav (i dagsläget bara ett embryo, behöver fyllas på med innehåll).
    * [Mall_Icke-funktionella_krav_upphandling_av_systemstod.docx](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Kravhantering/Upphandling/Mallar/Mall_Icke-funktionella_krav_upphandling_av_systemstod.docx ) - Mall för gemensamma icke-funktionella krav (i dagsläget ett utkast).
  *  [ arkitektur ]  ( arkitektur ) (Logisk)(Logisk_arkitektur)
    * [Referensmodell_arkitektur_oppna_program.ppt](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Logisk_arkitektur/Referensmodell_arkitektur_oppna_program.ppt )
    * [Modell_Referensarkitektur_oppna_program.EAP](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Logisk_arkitektur/Modell_Referensarkitektur_oppna_program.EAP ) - Modellfil på format för produkten Enterprise Architect.`*`
  *  [ arkitektur ]  ( arkitektur ) (Teknisk)(Teknisk_arkitektur)
    *  [ tredjepartskomponenter ]  ( tredjepartskomponenter ) (och)(ramverk)(över)(Förteckning)(Strukturerad_Forteckning)
    * Systemutveckling
      * Generellt
        * Konfigurationshantering
          *  [ https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/UseMavenReleasePlugin ]  ( https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/UseMavenReleasePlugin ) 
          * [ Anvisningar_Konfigurationshantering.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/Generellt/Konfigurationshantering/Anvisningar_Konfigurationshantering.doc ) - Detaljerade anvisningar om hur man versionerar maven-artefakter, lablar i subversion etc.
          * [  Anvisningar_Verktyg_Subversion.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/Generellt/Konfigurationshantering/Anvisningar_Verktyg_Subversion.doc )
        * !WebServices
          *  [ Anvisningar_WSDL_design ]  ( Anvisningar_WSDL_design ) 
          *  [ Anvisningar_Versionering_XMLSchema ]  ( Anvisningar_Versionering_XMLSchema ) 
      * Java EE
        *  [ utvecklingsmiljön ]  ( utvecklingsmiljön ) (av)(Uppsättning)(Anvisningar_Utvecklingsmiljo)
        *  [ källkodsstruktur ]  ( källkodsstruktur ) (Referensarkitekturens)(Anvisningar_Kallkodstruktur)
        *  [ verksamhetskomponenter ]  ( verksamhetskomponenter ) (mellan)(Beroenden)(Anvisningar_Beroenden_Mellan_Komponenter)
        * [Anvisningar_Anslutningsskikt_Webb.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/JavaEE/Anvisningar_Anslutningsskikt_Webb.doc )
        *  [ XForms ]  ( XForms ) (anslutningsskikt)(för)(Anvisningar)(Anvisningar_Anslutningsskikt_formularhantering_XForms)
        * [Anvisningar_Anslutningsskikt_Portlet.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/JavaEE/Anvisningar_Anslutningsskikt_Portlet.doc )
        *  [ webbservices ]  ( webbservices ) (anslutningsskikt)(för)(Anvisningar)(Anvisningar_Anslutningsskikt_WebServices)
        *  [ verksamhetsskiktet ]  ( verksamhetsskiktet ) (för)(Anvisningar)(Anvisningar_Verksamhetsskikt)
        *  [ resursskiktet ]  ( resursskiktet ) (för)(Anvisningar)(Anvisningar_Resursskikt)
        * [  Anvisningar_Kontinuerlig_Integration.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/JavaEE/Anvisningar_Kontinuerlig_Integration.doc ) - Information om kontinuerlig integration (informationen är inaktuell och behöver uppdateras efter open sourcening).
  * Övriga presentationer
    * [Tekniskt_ramverk_portal_VGR.ppt](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Presentationer/Tekniskt_ramverk_portal_VGR.ppt ) - Presentation som hölls för Göteborgs stad Intraservice 2008  (ouppdaterad - se hellre [Referensarkitektur_översikt.ppt](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Introduktion/Referensarkitektur_oversikt.ppt )).
    * [Teknisk_presentation_Callista_Developer_Conference_2008.ppt](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Presentationer/Teknisk_presentation_Callista_Developer_Conference_2008.ppt ) - Teknisk presentation på Callista Developer Conference 2008. Beskriver den tekniska arkitekturen inkl dess motivationsfaktorer (ouppdaterad - se hellre [Referensarkitektur_översikt.ppt](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Introduktion/Referensarkitektur_oversikt.ppt )).
    * [XForms-utredning.pptx](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Presentationer/XForms-utredning.pptx ) - Resultatet av den XForms-utredning som genomfördes under våren 2009. Undersökta XForms-implementationer var Orbeon samt Chiba.

`*` Produktsida: http://www.sparxsystems.com.au/products/. Gratis "Viewer" kan laddas ner här: http://www.sparxsystems.com.au/bin/EALite.exe
