


# Inneh�ll 

* Inneh�ll 
* Introduktion 
* Referensarkitekturens syfte 
* Vad �r en referensarkitektur? 
* Referensarkitekturens indelning 
* L�sanvisning 
 * Logisk arkitektur 
 * Teknisk arkitektur 
 * F�r utvecklare av referensarkitekturen 
* Fullst�ndig dokumentlista 
# Introduktion 
	
Denna sida ska ge en snabb introduktion till referensarkitekturen (f�rkortad RA) och den dokumentation och exempel som finns.
Fr�mst g�rs det i form av l�sanvisningar och h�nvisning till kodexempel.
# Referensarkitekturens syfte 
Det �vergripande syftet med att ha en referensarkitektur �r att styra alla projekt mot en gemensam arkitektur. F�rdelarna med detta �r m�nga:

  * Projektekonomi
    * Generellt: Korta projekttiden
    * Minska tiden f�r upps�ttning av projektets infrastruktur
    * Minska m�ngden "teknisk forskning" i projekten
    * Etc.
  * IT-ekonomi
    * �kad livsl�ngd p� utvecklade system
    * Flexibelt nyttjande av personal/konsulter
    * Minskade utbildningskostnader
  * Verksamhetsnytta
    * V�lintegrerade grundfunktioner tv�rs system, t ex inloggning
  * N� tydlighet i arkitekturarbetet
    * Kraven p� arkitektur �r k�nda f�r projekten

# Vad �r en referensarkitektur? 

En referensarkitektur �r en abstrakt arkitektur som anv�nds som en mall f�r att skapa konkreta arkitekturer. Referensarkitekturen inneh�ller principer och guidelines som best�mmer hur system skall designas.

Motivet f�r referensarkitekturen �r vanligtvis en �vergripande vision och ett antal krav. Se  [ Vision_och_krav ]  ( Vision_och_krav )  f�r en genomg�ng av den vision och de konkreta krav som ligger bakom �ppna programs referensarkitektur.

�ppna programs referensarkitektur best�r av f�ljande delar:

  * En logisk arkitektur underst�dd av ett antal _referensmodeller_
    * Referensmodellerna definierar de termer och begrepp som anv�nds d� vi diskuterar arkitektur, t ex vad inneb�r begreppen "system" och "komponent" och hur relaterar de till varandra?
    * En mer konkret _teknisk arkitektur_, inneh�llande principer och riktlinjer f�r hur de logiska referesmodellerna konkret skall implementeras:
    * �vergripande principer som best�mmer hur system skall designas f�r att uppfylla visionen
    * Konkreta regelverk/anvisningar som hj�lper projekten att uppfylla principerna
    * Exempelapplikationer och Proof of Concepts (PoC)
    * Ramverkskod, verktyg f�r kodgenerering etc


# Referensarkitekturens indelning 
Referensarktekturen best�r av den �verordnade logiska modellen (_referensmodellen_) samt den implementationsn�ra _tekniska arkitekturen_, som beskriver hur referensarkitekturen skall realiseras.

Till den tekniska arkitekturen h�r �ven dokumentation f�r systemutvecklingsst�d som inte direkt har med arkitektur att g�ra men som st�djer den. I den tekniska arkitekturen ing�r �ven referensapplikationer och andra kodexempel.

# L�sanvisning 

Presentationen [Referensarkitektur_�versikt.ppt](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Introduktion/Referensarkitektur_oversikt.ppt ) ger en bra �verblick �ver hela referensarkitekturen och kan d�rmed vara l�mplig att b�rja med.

Sedan rekommenderas att f�rst l�sa igenom de delar som beskriver den logiska arkitekturen inkl referens-modellerna f�r att f� en konceptuell f�rst�else.

## Logisk arkitektur 
Den logiska arkitekturen inklusive referensmodellerna beskrivs p� sidan  [ Logisk_arkitektur ]  ( Logisk_arkitektur ) .

## Teknisk arkitektur 
En inledande introduktion finns p� sidan  [ Teknisk_arkitektur ]  ( Teknisk_arkitektur ) . Detaljerade anvisningar finns sedan inom ett antal omr�den, se nedan eller  [ Teknisk_arkitektur ]  ( Teknisk_arkitektur )  f�r en l�nklista. F�r kodexempel h�nvisas till referensapplikation(erna) samt �vriga kodexempel (PoC) f�r specifika aspekter (t ex versionering av webservices). En �versikt �ver vilka kodexempel som finns ges p� introduktionssidan.

## F�r utvecklare av referensarkitekturen 

Nya utvecklare i referensarkitekturprojektet (eller de som �r intresserade av sj�lva referensarkitekturens k�llkod, i form av ramverkskod etc) h�nvisar vi till sidan  [ Introduktion_for_RA_committers ]  ( Introduktion_for_RA_committers ) .

# Fullst�ndig dokumentlista 

F�ljande wikisidor och dokument finns inom referensarkitekturen:

  *  [ Referensarkitekturprojektet ]  ( Referensarkitekturprojektet ) (f�r)(Todo-lista)(Todo_RA) - Utest�ende punkter och f�rb�ttringar.
  *  [ Referensarkitekturprojektet ]  ( Referensarkitekturprojektet ) (i)(committers)(f�r)(Introduktion)(Introduktion_for_RA_committers) - H�r beskrivs kortfattat hur man hittar i de olika projekt som utg�r k�llkoden f�r sj�lva referensarkitekturen, inkl ramverkskod och maven plugin etc.
  * [Referensarkitektur_�versikt.ppt](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Introduktion/Referensarkitektur_oversikt.ppt ) - �vergripande presentation �ver hela RA.
  *  [ krav ]  ( krav ) (och)(Vision)(Vision_och_krav) - Vision f�r och krav p� referensarkitekturen
  * Kravhantering
    * [Gemensamma_Icke-funktionella_krav_upphandling_av_systemstod.docx](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Kravhantering/Upphandling/Gemensamma_krav/Gemensamma_Icke-funktionella_krav_upphandling_av_systemstod.docx ) - Dokumentet �r t�nkt att samla gemensamma, icke-funktionella krav (i dagsl�get bara ett embryo, beh�ver fyllas p� med inneh�ll).
    * [Mall_Icke-funktionella_krav_upphandling_av_systemstod.docx](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Kravhantering/Upphandling/Mallar/Mall_Icke-funktionella_krav_upphandling_av_systemstod.docx ) - Mall f�r gemensamma icke-funktionella krav (i dagsl�get ett utkast).
  *  [ arkitektur ]  ( arkitektur ) (Logisk)(Logisk_arkitektur)
    * [Referensmodell_arkitektur_oppna_program.ppt](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Logisk_arkitektur/Referensmodell_arkitektur_oppna_program.ppt )
    * [Modell_Referensarkitektur_oppna_program.EAP](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Logisk_arkitektur/Modell_Referensarkitektur_oppna_program.EAP ) - Modellfil p� format f�r produkten Enterprise Architect.`*`
  *  [ arkitektur ]  ( arkitektur ) (Teknisk)(Teknisk_arkitektur)
    *  [ tredjepartskomponenter ]  ( tredjepartskomponenter ) (och)(ramverk)(�ver)(F�rteckning)(Strukturerad_Forteckning)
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
        *  [ utvecklingsmilj�n ]  ( utvecklingsmilj�n ) (av)(Upps�ttning)(Anvisningar_Utvecklingsmiljo)
        *  [ k�llkodsstruktur ]  ( k�llkodsstruktur ) (Referensarkitekturens)(Anvisningar_Kallkodstruktur)
        *  [ verksamhetskomponenter ]  ( verksamhetskomponenter ) (mellan)(Beroenden)(Anvisningar_Beroenden_Mellan_Komponenter)
        * [Anvisningar_Anslutningsskikt_Webb.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/JavaEE/Anvisningar_Anslutningsskikt_Webb.doc )
        *  [ XForms ]  ( XForms ) (anslutningsskikt)(f�r)(Anvisningar)(Anvisningar_Anslutningsskikt_formularhantering_XForms)
        * [Anvisningar_Anslutningsskikt_Portlet.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/JavaEE/Anvisningar_Anslutningsskikt_Portlet.doc )
        *  [ webbservices ]  ( webbservices ) (anslutningsskikt)(f�r)(Anvisningar)(Anvisningar_Anslutningsskikt_WebServices)
        *  [ verksamhetsskiktet ]  ( verksamhetsskiktet ) (f�r)(Anvisningar)(Anvisningar_Verksamhetsskikt)
        *  [ resursskiktet ]  ( resursskiktet ) (f�r)(Anvisningar)(Anvisningar_Resursskikt)
        * [  Anvisningar_Kontinuerlig_Integration.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/JavaEE/Anvisningar_Kontinuerlig_Integration.doc ) - Information om kontinuerlig integration (informationen �r inaktuell och beh�ver uppdateras efter open sourcening).
  * �vriga presentationer
    * [Tekniskt_ramverk_portal_VGR.ppt](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Presentationer/Tekniskt_ramverk_portal_VGR.ppt ) - Presentation som h�lls f�r G�teborgs stad Intraservice 2008  (ouppdaterad - se hellre [Referensarkitektur_�versikt.ppt](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Introduktion/Referensarkitektur_oversikt.ppt )).
    * [Teknisk_presentation_Callista_Developer_Conference_2008.ppt](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Presentationer/Teknisk_presentation_Callista_Developer_Conference_2008.ppt ) - Teknisk presentation p� Callista Developer Conference 2008. Beskriver den tekniska arkitekturen inkl dess motivationsfaktorer (ouppdaterad - se hellre [Referensarkitektur_�versikt.ppt](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Introduktion/Referensarkitektur_oversikt.ppt )).
    * [XForms-utredning.pptx](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Presentationer/XForms-utredning.pptx ) - Resultatet av den XForms-utredning som genomf�rdes under v�ren 2009. Unders�kta XForms-implementationer var Orbeon samt Chiba.

`*` Produktsida: http://www.sparxsystems.com.au/products/. Gratis "Viewer" kan laddas ner h�r: http://www.sparxsystems.com.au/bin/EALite.exe
