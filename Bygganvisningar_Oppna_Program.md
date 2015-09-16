


#Innehåll

*Innehåll
*Förutsättningar
*Profiler
 *open
 *internal
 *prod
 *itest
* Att göra en release till maven-repot 
 *Om corporate pom 2.0+:
*name -Dpassword
*name -Dpassword
*"-Dgpg.passphrase
 *Om corporate pom < 2.0:
*true -Darguments
*"-Pinternal" -Darguments
* Paketering för produktion 
#Förutsättningar
  * Använd Maven enligt [anvisningar](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Utvecklingsmiljo#Skapa_nya_system_och_verksamhetskomponenter ).
  * Använd [corporate-pommen](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/CorporatePom ).

#Profiler
Det finns i dagsläget två profiler:

##open
OBS! Gäller enbart 1.X-releaser av corporate pom.

Används som standard för alla projekt skapade med [javg-pluginet](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Utvecklingsmiljo#Skapa_nya_system_och_verksamhetskomponenter ). Standard-konfigurationen förutsätter att projektet finns tillängligt via Google code (oppna-program-`<`projektnamn`>`). Open-profilen använder ett maven-plugin för att lägga till licenstext i början på alla källkodsfiler.

När open-profilen används exkluderas alla filer som heter `security.properties`, vilka förväntas innehålla användaruppgifter eller andra hemligheter, i byggda war-filer.

##internal
OBS! Gäller enbart 1.X-releaser av corporate pom.

Används för interna projekt, dvs ej öppen källkod. Corporate-pommen stipulerar att dessa huserar hos VGR.

##prod
Används vid bygge för produktion och innebär viss optimering.

##itest
Används för integrationstest som ligger i ett källkodspaket som heter `integrationtest` under `src/test/java/`.

# Att göra en release till maven-repot 

 * Säkerställ att ditt lokala SVN repository är uppdaterat och att alla filer är incheckade.
 * Innan en release görs *måste* Öppna programs  [ "doneness"-kriterier ]  ( "doneness"-kriterier ) (Doneness_Criterias) vara uppfyllda.
 * Se till att eventuell  [ mergas ]  ( mergas ) (brancher)(Merge_branch_to_trunk) in i trunk innan release 
 * Använd mavens [release-plugin](http://maven.apache.org/plugins/maven-release-plugin/ ) och förstå vad det gör innan du gör nedanstående.
 * Lösenord till svn-repot konfigureras så [här](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Utvecklingsmiljo#Konfiguration ).

Från och med version 2.0 av corporate pom publiceras artefakterna hos [Sonatypes Maven-repository för öppna projekt](http://nexus.sonatype.org/oss-repository-hosting.html ). För att detta ska fungera bör server-definitionen för denna repository läggas in i din settings.xml (hemkatalog/.m2/settings.xml):

Utgå från filen [settings.xml](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/src/tools/maven-settings/settings.xml ) 
(Se vidare i instruktionerna för att sätta upp [utvecklings miljön](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Utvecklingsmiljo#Konfiguration ))


    <server>
      <id>sonatype-nexus</id>
      <username>oppna-program</username>
      <password>PASSWORD_HERE</password>
    </server>
    

Kommandon som måste vara tillgängliga lokalt: svn, mvn och [gpg](http://www.sonatype.com/people/2010/01/how-to-generate-pgp-signatures-with-maven/ ). GPG-nyckeln finns tillgänglig i VGRs interna subversion-repository på svn://svn.vgregion.se/vgr/secrets/oppna-program-gpg-key/oppna-program-private.key. Denna måste sedan importeras i gpg (gpg --import oppna-program-private.key).

Det är några få skillnader i handhavandet beroende på vilken version av corporate pom som projektet använder:<br>
 * [Om corporate pom 2.0+:](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Bygganvisningar_Oppna_Program#Om_corporate_pom_2.0+: )<br>
 * [https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Bygganvisningar_Oppna_Program#Om_corporate_pom_<

Kör enligt följande: 
##Om corporate pom 2.0+:


  1.  *`mvn release:prepare -DdryRun=true`* [läs mer om dry run här](http://maven.apache.org/plugins/maven-release-plugin/prepare-mojo.html#dryRun )
     (man kan lägga på kommando flaggan *-B* för att öka versionsnumreringen med ett steg automatiskt) 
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
   kör `svn update` följt av `mvn release:prepare` igen
   ([se vidare för en utförlig förklaring](http://weblogs.java.net/blog/2008/12/18/subversion-maven-and-release-plugin ))
   * Om något går fel:*` mvn release:rollback  release:clean`* (Det är inte alltid möjligt att köra release:rollback beronede på vilket fel som inträffat. Vid dryRun körningar räcker det dock med release:clean.)
   * Om man får problem med authorization i release:prepare:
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
    kör:*` mvn release:prepare -Dusername#name -Dpasswordpw`* </br>
      (ovanstående username och password är de svn kontouppgifter som du checkade ut projektet med)
    [beskrivning av felet finner du här](http://www.rosshuggett.com/2010/06/solution-to-svn-authorization-failed.html )

  1.  Om release:prepare gick bra: 
    *`*mvn release:perform -Darguments#"-Dgpg.passphraselösenord"* </br>
       (ovanstående password är password till maven repot där releasen skall lagras)
  1.  Sonartype Nexus sumbit till release-repository:
    * Öppna-projekt:
     Om releasandet ovan gick bra och du har använt corporate pom 2.0+ eller senare så att artefakterna har skickats till staging-arean på Sonatypes Nexus-repository är nästa steg att validera och submitta för överflyttning till release-repositoryt. Logga in på [Öppna programs staging-area](http://oss.sonatype.org/index.html#staging ) och välj Close följt av Release om valideringen lyckades.
    * Interna projekt:
     Staging är inte aktiverat på det interna repositoriet. Man kan dock validera att allt ser riktigt ut.
     Gå till `http://portalutv.vgregion.se/nexus` och leta upp releasen i Releases.

##Om corporate pom < 2.0:
  1.  `mvn release:prepare -DdryRun#true -Darguments"-Pinternal"` (skippa -Darguments om open-profilen ska användas, lägg på argumentet -B för att automatiskt stega till nästa version). 
  1.  verifiera att maven bygget lyckas (skall visa BUILD SUCCESSFUL)
  1.  `mvn release:clean`
  1.  `mvn release:prepare -Darguments="-Pinternal"` (skippa -Darguments om open-profilen ska användas)
   * Om release:prepare misslyckas med
        ERROR BUILD FAILURE<br>
        INFO ------------------------------------------------------------------------<br>
        INFO Unable to tag SCM<br>
        Provider message:<br>
        The svn tag command failed.<br>
        Command output:<br>
        svn: Commit failed (details follow):<br>
        svn: File '/svn/tags/commons-util-system-1.2/core-bc/composites/schema/pom.xml' already exists<br>
   kör `svn update` följt av `mvn release:prepare ...` igen
   ([se vidare för en utförlig förklaring](http://weblogs.java.net/blog/2008/12/18/subversion-maven-and-release-plugin ))
   * Om något går fel: `mvn release:rollback  release:clean` (Det är inte alltid möjligt att köra release:rollback beronede på vilket fel som inträffat. Vid dryRun körningar räcker det dock med release:clean.)
  1.  Om release:prepare gick bra: `mvn release:perform -Darguments#"-Pinternal" -Darguments"-Dgpg.passphrase=lösenord"` </br>
(skippa -Darguments="-Pinternal" om open-profilen ska användas, ovanstående lösenord är lösenordet till det Maven repo där den byggda artifakten skall lagras.)


Om releasandet ovan gick bra och du har använt corporate pom 2.0+ eller senare så att artefakterna har skickats till staging-arean på Sonatypes Nexus-repository är nästa steg att validera och submitta för överflyttning till release-repositoryt. Logga in på [Öppna programs staging-area](http://oss.sonatype.org/index.html#staging ) och välj Close följt av Promote om valideringen lyckades.

# Paketering för produktion 
Driftsättningsbara artefakter sparas inte i maven-repot. För att bygga för produktionssättning ska följande göras:

  1.  Checka ut önskad tag (som har skapats av release-pluginet) med lämplig subversion-klient (t.ex.: `svn co https://github.com/Vastra-Gotalandsregionen/oppna-program-tyck-till/raw/gh-pages/tags/tyck-till-system-1.2 oppna-program-read-only`).
  1.  Om projektet innehåller hemligheter, skapa och lägg till `security.properties` i src/main/resources/ under lämplig [modul](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Kallkodstruktur#modules ). Viss ledning bör finnas i form av en `security.properties.template` som hittas på samma ställe.
  1.  Bygg med maven: `mvn package -Pprod` (OBS! Enbart prod-profilen.)
  1.  Artefakten hittas i `target` i modulens katalog.
  1.  Verifiera att den war fil du tänker deploya har samma namn som existerande portlet (portleten hittas: liferay../tomcat../webapps/), annars döp om war filen.
