#labels Featured,Project-RA
# Innehåll 
 * labels Featured,Project-RA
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
    * Minska mängden �?teknisk forskning�? i projekten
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

Motivet för referensarkitekturen är vanligtvis en övergripande vision och ett antal krav. Se [Vision_och_krav.md]för en genomgång av den vision och de konkreta krav som ligger bakom öppna programs referensarkitektur.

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

Presentationen [Referensarkitektur_översikt.pp](http://oppna-program.googlecode.com/svn/reference-architecture/trunk/docs/Introduktion/Referensarkitektur_oversikt.ppt) ger en bra överblick över hela referensarkitekturen och kan därmed vara lämplig att börja med.

Sedan rekommenderas att först läsa igenom de delar som beskriver den logiska arkitekturen inkl referens-modellerna för att få en konceptuell förståelse.

## Logisk arkitektur 
Den logiska arkitekturen inklusive referensmodellerna beskrivs på sidan [Logisk_arkitektur.md]

## Teknisk arkitektur 
En inledande introduktion finns på sidan [Teknisk_arkitektur.md] Detaljerade anvisningar finns sedan inom ett antal områden, se nedan eller [Teknisk_arkitektur.md]för en länklista. För kodexempel hänvisas till referensapplikation(erna) samt övriga kodexempel (PoC) för specifika aspekter (t ex versionering av webservices). En översikt över vilka kodexempel som finns ges på introduktionssidan.

## För utvecklare av referensarkitekturen 

Nya utvecklare i referensarkitekturprojektet (eller de som är intresserade av själva referensarkitekturens källkod, i form av ramverkskod etc) hänvisar vi till sidan [Introduktion_for_RA_committers.md]

# Fullständig dokumentlista 

Följande wikisidor och dokument finns inom referensarkitekturen:

  * [Todo-lista för Referensarkitekturprojekte](Todo_RA) - Utestående punkter och förbättringar.
  * [Introduktion för committers i Referensarkitekturprojekte](Introduktion_for_RA_committers) - Här beskrivs kortfattat hur man hittar i de olika projekt som utgör källkoden för själva referensarkitekturen, inkl ramverkskod och maven plugin etc.
  * [Referensarkitektur_översikt.pp](http://oppna-program.googlecode.com/svn/reference-architecture/trunk/docs/Introduktion/Referensarkitektur_oversikt.ppt) - Övergripande presentation över hela RA.
  * [Vision och kra](Vision_och_krav) - Vision för och krav på referensarkitekturen
  * Kravhantering
    * [Gemensamma_Icke-funktionella_krav_upphandling_av_systemstod.doc](http://oppna-program.googlecode.com/svn/reference-architecture/trunk/docs/Kravhantering/Upphandling/Gemensamma_krav/Gemensamma_Icke-funktionella_krav_upphandling_av_systemstod.docx) - Dokumentet är tänkt att samla gemensamma, icke-funktionella krav (i dagsläget bara ett embryo, behöver fyllas på med innehåll).
    * [Mall_Icke-funktionella_krav_upphandling_av_systemstod.doc](http://oppna-program.googlecode.com/svn/reference-architecture/trunk/docs/Kravhantering/Upphandling/Mallar/Mall_Icke-funktionella_krav_upphandling_av_systemstod.docx) - Mall för gemensamma icke-funktionella krav (i dagsläget ett utkast).
  * [Logisk arkitektu](Logisk_arkitektur)
    * [Referensmodell_arkitektur_oppna_program.pp](http://oppna-program.googlecode.com/svn/reference-architecture/trunk/docs/Logisk_arkitektur/Referensmodell_arkitektur_oppna_program.ppt)
    * [Modell_Referensarkitektur_oppna_program.EA](http://oppna-program.googlecode.com/svn/reference-architecture/trunk/docs/Logisk_arkitektur/Modell_Referensarkitektur_oppna_program.EAP) - Modellfil på format för produkten Enterprise Architect.`*`
  * [Teknisk arkitektu](Teknisk_arkitektur)
    * [Förteckning över ramverk och tredjepartskomponente](Strukturerad_Forteckning)
    * Systemutveckling
      * Generellt
        * Konfigurationshantering
          * [http://code.google.com/p/oppna-program/wiki/UseMavenReleasePlugi.md]
          * [ Anvisningar_Konfigurationshantering.do](http://oppna-program.googlecode.com/svn/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/Generellt/Konfigurationshantering/Anvisningar_Konfigurationshantering.doc) - Detaljerade anvisningar om hur man versionerar maven-artefakter, lablar i subversion etc.
          * [  Anvisningar_Verktyg_Subversion.do](http://oppna-program.googlecode.com/svn/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/Generellt/Konfigurationshantering/Anvisningar_Verktyg_Subversion.doc)
        * !WebServices
          * [Anvisningar_WSDL_desig.md]
          * [Anvisningar_Versionering_XMLSchem.md]
      * Java EE
        * [Uppsättning av utvecklingsmiljö](Anvisningar_Utvecklingsmiljo)
        * [Referensarkitekturens källkodsstruktu](Anvisningar_Kallkodstruktur)
        * [Beroenden mellan verksamhetskomponente](Anvisningar_Beroenden_Mellan_Komponenter)
        * [Anvisningar_Anslutningsskikt_Webb.do](http://oppna-program.googlecode.com/svn/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/JavaEE/Anvisningar_Anslutningsskikt_Webb.doc)
        * [Anvisningar för anslutningsskikt XForm](Anvisningar_Anslutningsskikt_formularhantering_XForms)
        * [Anvisningar_Anslutningsskikt_Portlet.do](http://oppna-program.googlecode.com/svn/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/JavaEE/Anvisningar_Anslutningsskikt_Portlet.doc)
        * [Anvisningar för anslutningsskikt webbservice](Anvisningar_Anslutningsskikt_WebServices)
        * [Anvisningar för verksamhetsskikte](Anvisningar_Verksamhetsskikt)
        * [Anvisningar för resursskikte](Anvisningar_Resursskikt)
        * [  Anvisningar_Kontinuerlig_Integration.do](http://oppna-program.googlecode.com/svn/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/JavaEE/Anvisningar_Kontinuerlig_Integration.doc) - Information om kontinuerlig integration (informationen är inaktuell och behöver uppdateras efter open sourcening).
  * Övriga presentationer
    * [Tekniskt_ramverk_portal_VGR.pp](http://oppna-program.googlecode.com/svn/reference-architecture/trunk/docs/Presentationer/Tekniskt_ramverk_portal_VGR.ppt) - Presentation som hölls för Göteborgs stad Intraservice 2008  (ouppdaterad - se hellre [http://oppna-program.googlecode.com/svn/reference-architecture/trunk/docs/Introduktion/Referensarkitektur_oversikt.ppt Referensarkitektur_översikt.ppt.md].
    * [Teknisk_presentation_Callista_Developer_Conference_2008.pp](http://oppna-program.googlecode.com/svn/reference-architecture/trunk/docs/Presentationer/Teknisk_presentation_Callista_Developer_Conference_2008.ppt) - Teknisk presentation på Callista Developer Conference 2008. Beskriver den tekniska arkitekturen inkl dess motivationsfaktorer (ouppdaterad - se hellre [http://oppna-program.googlecode.com/svn/reference-architecture/trunk/docs/Introduktion/Referensarkitektur_oversikt.ppt Referensarkitektur_översikt.ppt.md].
    * [XForms-utredning.ppt](http://oppna-program.googlecode.com/svn/reference-architecture/trunk/docs/Presentationer/XForms-utredning.pptx) - Resultatet av den XForms-utredning som genomfördes under våren 2009. Undersökta XForms-implementationer var Orbeon samt Chiba.

`*` Produktsida: http://www.sparxsystems.com.au/products/. Gratis "Viewer" kan laddas ner här: http://www.sparxsystems.com.au/bin/EALite.exe
