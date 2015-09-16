


#Inneh�ll

*Inneh�ll
*F�ruts�ttningar
*Profiler
 *open
 *internal
 *prod
 *itest
* Att g�ra en release till maven-repot 
 *Om corporate pom 2.0+:
*name -Dpassword
*name -Dpassword
*"-Dgpg.passphrase
 *Om corporate pom < 2.0:
*true -Darguments
*"-Pinternal" -Darguments
* Paketering f�r produktion 
#F�ruts�ttningar
  * Anv�nd Maven enligt [anvisningar](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Utvecklingsmiljo#Skapa_nya_system_och_verksamhetskomponenter ).
  * Anv�nd [corporate-pommen](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/CorporatePom ).

#Profiler
Det finns i dagsl�get tv� profiler:

##open
OBS! G�ller enbart 1.X-releaser av corporate pom.

Anv�nds som standard f�r alla projekt skapade med [javg-pluginet](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Utvecklingsmiljo#Skapa_nya_system_och_verksamhetskomponenter ). Standard-konfigurationen f�ruts�tter att projektet finns till�ngligt via Google code (oppna-program-`<`projektnamn`>`). Open-profilen anv�nder ett maven-plugin f�r att l�gga till licenstext i b�rjan p� alla k�llkodsfiler.

N�r open-profilen anv�nds exkluderas alla filer som heter `security.properties`, vilka f�rv�ntas inneh�lla anv�ndaruppgifter eller andra hemligheter, i byggda war-filer.

##internal
OBS! G�ller enbart 1.X-releaser av corporate pom.

Anv�nds f�r interna projekt, dvs ej �ppen k�llkod. Corporate-pommen stipulerar att dessa huserar hos VGR.

##prod
Anv�nds vid bygge f�r produktion och inneb�r viss optimering.

##itest
Anv�nds f�r integrationstest som ligger i ett k�llkodspaket som heter `integrationtest` under `src/test/java/`.

# Att g�ra en release till maven-repot 

 * S�kerst�ll att ditt lokala SVN repository �r uppdaterat och att alla filer �r incheckade.
 * Innan en release g�rs *m�ste* �ppna programs  [ "doneness"-kriterier ]  ( "doneness"-kriterier ) (Doneness_Criterias) vara uppfyllda.
 * Se till att eventuell  [ mergas ]  ( mergas ) (brancher)(Merge_branch_to_trunk) in i trunk innan release 
 * Anv�nd mavens [release-plugin](http://maven.apache.org/plugins/maven-release-plugin/ ) och f�rst� vad det g�r innan du g�r nedanst�ende.
 * L�senord till svn-repot konfigureras s� [h�r](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Utvecklingsmiljo#Konfiguration ).

Fr�n och med version 2.0 av corporate pom publiceras artefakterna hos [Sonatypes Maven-repository f�r �ppna projekt](http://nexus.sonatype.org/oss-repository-hosting.html ). F�r att detta ska fungera b�r server-definitionen f�r denna repository l�ggas in i din settings.xml (hemkatalog/.m2/settings.xml):

Utg� fr�n filen [settings.xml](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/src/tools/maven-settings/settings.xml ) 
(Se vidare i instruktionerna f�r att s�tta upp [utvecklings milj�n](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Utvecklingsmiljo#Konfiguration ))


    <server>
      <id>sonatype-nexus</id>
      <username>oppna-program</username>
      <password>PASSWORD_HERE</password>
    </server>
    

Kommandon som m�ste vara tillg�ngliga lokalt: svn, mvn och [gpg](http://www.sonatype.com/people/2010/01/how-to-generate-pgp-signatures-with-maven/ ). GPG-nyckeln finns tillg�nglig i VGRs interna subversion-repository p� svn://svn.vgregion.se/vgr/secrets/oppna-program-gpg-key/oppna-program-private.key. Denna m�ste sedan importeras i gpg (gpg --import oppna-program-private.key).

Det �r n�gra f� skillnader i handhavandet beroende p� vilken version av corporate pom som projektet anv�nder:<br>
 * [Om corporate pom 2.0+:](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Bygganvisningar_Oppna_Program#Om_corporate_pom_2.0+: )<br>
 * [https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Bygganvisningar_Oppna_Program#Om_corporate_pom_<

K�r enligt f�ljande: 
##Om corporate pom 2.0+:


  1.  *`mvn release:prepare -DdryRun=true`* [l�s mer om dry run h�r](http://maven.apache.org/plugins/maven-release-plugin/prepare-mojo.html#dryRun )
     (man kan l�gga p� kommando flaggan *-B* f�r att �ka versionsnumreringen med ett steg automatiskt) 
  1.  verifiera att maven bygget lyckas (skall visa BUILD SUCCESSFUL)
  1.  *`mvn release:clean`*
  1.  *`mvn release:prepare`* (alternativt *` mvn release:prepare -Dusername#name -Dpasswordpw`*)
   * Om release:prepare misslyckas med
        ERROR BUILD FAILURE<br>
        INFO ------------------------------------------------------------------------<br>
        INFO Unable to tag SCM<br>
        Provider message:<br>
        The svn tag command failed.<br>
        Command output:<br>
        svn: Commit failed (details follow):<br>
        svn: File '/svn/tags/commons-util-system-1.2/core-bc/composites/schema/pom.xml' already exists<br>
   k�r `svn update` f�ljt av `mvn release:prepare` igen
   ([se vidare f�r en utf�rlig f�rklaring](http://weblogs.java.net/blog/2008/12/18/subversion-maven-and-release-plugin ))
   * Om n�got g�r fel:*` mvn release:rollback  release:clean`* (Det �r inte alltid m�jligt att k�ra release:rollback beronede p� vilket fel som intr�ffat. Vid dryRun k�rningar r�cker det dock med release:clean.)
   * Om man f�r problem med authorization i release:prepare:
     INFO ------------------------------------------------------------------------<br>
     ERROR BUILD FAILURE<br>
     INFO ------------------------------------------------------------------------<br>
     INFO Unable to commit files<br>
     Provider message:<br>
     The svn command failed.<br>
     Command output:<br>
     svn: Commit failed (details follow):<br>
     svn: MKACTIVITY of '/svn/!svn/act/4cee154e-86a6-4d57-86d7-8c0b81bf4d4c': authorization failed: Could not authenticate to server: rejected Basic challenge (https://oppna-program-cv-iframe.googlecode.com)<br>
     <br>
    k�r:*` mvn release:prepare -Dusername#name -Dpasswordpw`* </br>
      (ovanst�ende username och password �r de svn kontouppgifter som du checkade ut projektet med)
    [beskrivning av felet finner du h�r](http://www.rosshuggett.com/2010/06/solution-to-svn-authorization-failed.html )

  1.  Om release:prepare gick bra: 
    *`*mvn release:perform -Darguments#"-Dgpg.passphrasel�senord"* </br>
       (ovanst�ende password �r password till maven repot d�r releasen skall lagras)
  1.  Sonartype Nexus sumbit till release-repository:
    * �ppna-projekt:
     Om releasandet ovan gick bra och du har anv�nt corporate pom 2.0+ eller senare s� att artefakterna har skickats till staging-arean p� Sonatypes Nexus-repository �r n�sta steg att validera och submitta f�r �verflyttning till release-repositoryt. Logga in p� [�ppna programs staging-area](http://oss.sonatype.org/index.html#staging ) och v�lj Close f�ljt av Release om valideringen lyckades.
    * Interna projekt:
     Staging �r inte aktiverat p� det interna repositoriet. Man kan dock validera att allt ser riktigt ut.
     G� till `http://portalutv.vgregion.se/nexus` och leta upp releasen i Releases.

##Om corporate pom < 2.0:
  1.  `mvn release:prepare -DdryRun#true -Darguments"-Pinternal"` (skippa -Darguments om open-profilen ska anv�ndas, l�gg p� argumentet -B f�r att automatiskt stega till n�sta version). 
  1.  verifiera att maven bygget lyckas (skall visa BUILD SUCCESSFUL)
  1.  `mvn release:clean`
  1.  `mvn release:prepare -Darguments="-Pinternal"` (skippa -Darguments om open-profilen ska anv�ndas)
   * Om release:prepare misslyckas med
        ERROR BUILD FAILURE<br>
        INFO ------------------------------------------------------------------------<br>
        INFO Unable to tag SCM<br>
        Provider message:<br>
        The svn tag command failed.<br>
        Command output:<br>
        svn: Commit failed (details follow):<br>
        svn: File '/svn/tags/commons-util-system-1.2/core-bc/composites/schema/pom.xml' already exists<br>
   k�r `svn update` f�ljt av `mvn release:prepare ...` igen
   ([se vidare f�r en utf�rlig f�rklaring](http://weblogs.java.net/blog/2008/12/18/subversion-maven-and-release-plugin ))
   * Om n�got g�r fel: `mvn release:rollback  release:clean` (Det �r inte alltid m�jligt att k�ra release:rollback beronede p� vilket fel som intr�ffat. Vid dryRun k�rningar r�cker det dock med release:clean.)
  1.  Om release:prepare gick bra: `mvn release:perform -Darguments#"-Pinternal" -Darguments"-Dgpg.passphrase=l�senord"` </br>
(skippa -Darguments="-Pinternal" om open-profilen ska anv�ndas, ovanst�ende l�senord �r l�senordet till det Maven repo d�r den byggda artifakten skall lagras.)


Om releasandet ovan gick bra och du har anv�nt corporate pom 2.0+ eller senare s� att artefakterna har skickats till staging-arean p� Sonatypes Nexus-repository �r n�sta steg att validera och submitta f�r �verflyttning till release-repositoryt. Logga in p� [�ppna programs staging-area](http://oss.sonatype.org/index.html#staging ) och v�lj Close f�ljt av Promote om valideringen lyckades.

# Paketering f�r produktion 
Drifts�ttningsbara artefakter sparas inte i maven-repot. F�r att bygga f�r produktionss�ttning ska f�ljande g�ras:

  1.  Checka ut �nskad tag (som har skapats av release-pluginet) med l�mplig subversion-klient (t.ex.: `svn co https://github.com/Vastra-Gotalandsregionen/oppna-program-tyck-till/raw/gh-pages/tags/tyck-till-system-1.2 oppna-program-read-only`).
  1.  Om projektet inneh�ller hemligheter, skapa och l�gg till `security.properties` i src/main/resources/ under l�mplig [modul](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Kallkodstruktur#modules ). Viss ledning b�r finnas i form av en `security.properties.template` som hittas p� samma st�lle.
  1.  Bygg med maven: `mvn package -Pprod` (OBS! Enbart prod-profilen.)
  1.  Artefakten hittas i `target` i modulens katalog.
  1.  Verifiera att den war fil du t�nker deploya har samma namn som existerande portlet (portleten hittas: liferay../tomcat../webapps/), annars d�p om war filen.
