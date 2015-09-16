



# Inneh�ll 

* Inneh�ll 
* Introduktion 
* CM-struktur 
* Bygge 
* Release  
# Introduktion 

Referensarkitekturen i sig innefattar fr�mst dokument, se  [ Introduktion_till_RA ]  ( Introduktion_till_RA )  f�r en �versikt. Ut�ver detta finns det referens-system, !PoCs, ramverkskod och kod f�r att generera upp skelett f�r system och komponenter. 

# CM-struktur 

Referensarkitekturen har f�ljade CM-struktur (de flesta underkatalogerna har readme-filer som fungerar som introduktion till resp. katalogs inneh�ll): 

  * reference-architecture
    * trunk
      * docs - h�r under ligger dokumentationen (de delar som ej ligger i wikin)
      * src
        * archived - Inneh�ller �ldre versioner av JAVG (pre Q3 2008) som sparats som referens. Se readme-filen i subversion f�r mer info. 
        * poc - Inneh�ller PoC-projekt, se  [ Teknisk_arkitektur ]  ( Teknisk_arkitektur )  f�r mer info. 
        * ref-systems - Inneh�ller referenssystemen (i dagsl�get endast ett). Se  [ Teknisk_arkitektur ]  ( Teknisk_arkitektur )  och readme.txt f�r mer info.
        * runtime - Ramverkskod som st�djer referensarkitekturen. De byggda artefakterna h�rifr�n anges som maven dependencies i de verksamhetskomponenter som bygger p� referensarkitekturen. 
        * tools - Inneh�ller bl a verktyg f�r generering av k�llkodsstrukturen (i form av en mavenplugin). 

# Bygge 

K�llkoden f�r referensarkitekturen i sig anv�nder Maven som byggsystem, precis som projekt som baserar sig p� referensarkitekturen. Man kan d�rf�r anv�nda samma instruktioner f�r att komma ig�ng med utveckling i referensarkitekturen i sig som med projekt baserade p� referensarkitekturen, se  [ Anvisningar_Utvecklingsmiljo ]  ( Anvisningar_Utvecklingsmiljo ) . 

# Release  

Att skapa en release: 

  * Kopiera fr�n trunk till tag
 
    svn copy -m "Taging for release"  https://oppna-program.googlecode.com/svn/reference-architecture/trunk/ 
    https://oppna-program.googlecode.com/svn/reference-architecture/tags/<release version>
    
  * Checka ut tagen

    svn co https://oppna-program.googlecode.com/svn/reference-architecture/tags/<release version>
    
  * Stega up versionen i trunk (�ndra javg-versionen i alla pom-filer). Not: Om det �r en milestone eller release candidate som releasas s� beh�vs ej detta - d� ska trunk ligga kvar p� SNAPSHOT.
    * Stega �ven upp versionen under taggen <javg.version> i  [template pomen](https://github.com/Vastra-Gotalandsregionen//oppna-program/source/browse/reference-architecture/trunk/src/tools/maven-plugins/javg-template-plugin/src/main/template/__svn_repo/trunk/pom.xml ) som anv�nds av maven-pluginen. Ex: `<javg.version>1.1-SNAPSHOT</javg.version>`
  * G�r commit p� trunk (om versionen har stegats upp):

    svn -m "Increasing version for new development in trunk" commit
    
  * �ndra versionen i alla pom-filer under tagen 
    * �ndra �ven versionen under taggen <javg.version> i filen /reference-architecture/branches/<release version>/src/tools/maven-plugins/javg-template-plugin/src/main/template/__svn_repo/trunk/pom.xml till aktuellt versionsnummer. Ex: `<javg.version>1.1-RC1</javg.version>` 
  * G�r commit p� tagen:

    svn -m "Setting version for release of <release version>" commit
    
  * Kontrollera s� att googleCode-svn-serverns anv�ndarnamn och l�senord st�mmer i mavenfilen $USER_HOME/.m2/settings.xml (se exempel [h�r](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/src/tools/maven-settings/settings.xml )). 
  * K�r sedan maven deploy i katalogen /tags/<release version>/src/ f�r att deploya maven-artefakterna till [://oppna-program.googlecode.com/svn/maven maven-repot](https) (TODO: ev b�r detta k�ras av byggservern):

    mvn deploy
    
  * Samla ihop alla filer, inkl dokument, och skapa en src-download: 
    * K�r `maven clean` i src-katalogen f�r att ta bort alla target-folders.
    * Ta bort alla svn-foldrar, t ex (p� Linux/Mac) med `find . -type d -name '*.svn' -print0 | xargs -0 rm -rdf`. Zippa ihop src+docs och l�gg upp filen under downloads. 
  * Not: F�r icke-bak�tkompatibla releaser (major-versioner) av RA kan vissa wiki-sidor beh�va sparas i enlighet med den tidigare versionen. Detta f�r bed�mas fr�n fall till fall. 
  * Not: Om en separat branch skulle beh�vas, t ex f�r buggfixar g�rs detta vid behov (dvs n�r f�rsta buggen skall fixas) genom att kopiera fr�n tags till branches:
 
    svn copy -m "Branching release"  https://oppna-program.googlecode.com/svn/reference-architecture/tags/<release version> 
    https://oppna-program.googlecode.com/svn/reference-architecture/branches/<release version>
     
