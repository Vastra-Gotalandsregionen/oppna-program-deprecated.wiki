




# Innehåll 


* Innehåll 
* Introduktion 
 * Referenser 
* Installation och uppsättning av Maven 
 * Installation av Maven 
 * Konfiguration 
 * Maven snabbstart 
  * Baskommandon 
* Checka ut källkoden från subversion 
* Installation och initial konfiguration av Eclipse för utveckling inom VGR 
* Sätta upp systemet i Eclipse 
 * Uppgradera installerad Maven eclipse-plugin 
 * Definiera en classpath-variabel för maven-repot 
 * Sätta upp External Tools för att köra maven-goals inne i Eclipse 
  * Definiera en variabel för Maven-programmet 
  * Definiera variabel för system-roten 
  * Lägg upp ett External Tool för att bygga hela systemet 
  * Lägg upp ett External Tool för att generera Eclipse-filer 
 * Bygg och skapa eclipse-projektfiler för systemet 
 * Importera projekten till Eclipse 
 * Skapa en byggkonfigurationer för de importerade projekten 
 * Uppsättning av Tomcat (vid utveckling av web applikationer)
 * Uppsättning av Liferay (vid utveckling av portlets)
 * Koppla till Subversion 
* Skapa nya system och verksamhetskomponenter 
 * Förutsättningar 
 * Skapa ett nytt system 
 * Skapa en verksamhetskomponent i ett befintligt system 
*Vidare läsning
 * Versionshantering av artefakter 
 * Generering av SNAPSHOT-artefakter 
 * Bygg- och Releasehantering av artefakter 

# Introduktion 
Här beskrivs hur man praktiskt kommer igång med referensarkitekturen, inklusive hur man sätter upp sin utvecklingsmiljö för att kunna utveckla och bygga ett system baserat på referensarkitekturen (RA) med en eller flera verksamhetskomponenter samt hur den RA-specifika maven-pluginen kan användas för att generera nya system och verksamhetskomponenter.

Denna beskrivning innehåller främst sådant som är specifikt för referensarkitekturen och dess källkodsstruktur. Det är inte en generell introduktion till [Maven](http://maven.apache.org ) eller [Eclipse](http://www.eclipse.org ).

## Referenser 
  * [Maven](http://maven.apache.org )
  *  [ Anvisningar_Kallkodstruktur ]  ( Anvisningar_Kallkodstruktur ) 
  *  [ Anvisningar_Beroenden_Mellan_Komponenter ]  ( Anvisningar_Beroenden_Mellan_Komponenter ) 
  * [  Anvisningar_Kontinuerlig_Integration.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/JavaEE/Anvisningar_Kontinuerlig_Integration.doc )
  * [ Anvisningar_Konfigurationshantering.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/Generellt/Konfigurationshantering/Anvisningar_Konfigurationshantering.doc )
  * [  Anvisningar_Verktyg_Subversion.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/Generellt/Konfigurationshantering/Anvisningar_Verktyg_Subversion.doc )
  * [Eclipse](http://www.eclipse.org )
  * [Maven Eclipse-plug-in](http://maven.apache.org/plugins/maven-eclipse-plugin/ )

# Installation och uppsättning av Maven 

Som byggsystem för RA-system används Maven (maven-3.0.3 eller senare). Följande sektion beskriver kort hur man installerar och kommer igång med Maven. Har du redan Maven installerat kan du hoppa till stycket, _Konfiguration_. 

## Installation av Maven 
Gör en standardinstallation enligt [Maven dokumentationen](http://maven.apache.org ). I korthet innebär det:
  1. 	ladda ned en distribution från [Maven](http://maven.apache.org ) (t.ex. maven-3.0.3-bin.zip)
  1. 	packa upp den (i t ex "C:\program", packa inte upp den i en sökväg som innehåller mellanslag som t ex "C:\Program Files")
  1. 	lägg till bin-biblioteket till operativsystemets path-variabel
  1. 	verifiera att variabeln JAVA_HOME är satt (Maven kräver ett installerat JDK)  t ex C:\program\jdk1.5.0_08 eller senare.
  1. 	testa installationen med 

    mvn -verify
     
Om allt gått väl, blir resultatet blir en utskriven lista med versionsnummer för Maven, Java VM och operativsystem.

## Konfiguration 

Börja med att placera filen [settings.xml](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/src/tools/maven-settings/settings.xml ) i:
`$USER_HOME/.m2/`
vilket under WindowsXP blir:
`C:\Documents and Settings\<USERNAME>\.m2`
I denna Maven-konfiguration finns inställningar för att kunna ladda upp Maven-artefakter på internt och publikt Maven-repository. Det finns även en profil som behövs för interna projekt för att hitta det interna Maven-repositoryt.

Om du utvecklar ett öppet projekt utanför VGRs nät är det nödvändigt att inaktivera profilen vgr-internal, antingen genom att kommentera bort den i settings.xml eller genom att ange parametern '-P -vgr-internal' vid varje bygge. Profilen vgr-internal gör att VGRs interna Maven-proxy används.

## Maven snabbstart 
### Baskommandon 
Här är en kort beskrivning av de vanligaste kommandon som ges till Maven (utföras i samma bibliotek som den pom.xml fil som ska användas):
Vanligaste användningen är att kombinera dessa argument ("goal" i Maven terminologi):


    mvn clean install
    


*clean*: tar bort gamla byggartefakter.

    mvn clean
    

*install*: bygg artefakter och installera i det lokala Maven-repositoriet.

    mvn install
    


*deploy*: deploya artefakter och installera i det centrala Maven-repositoriet (default till ett svn-baserat repo mha wagon-svn, se _Konfiguration_ ovan).

    mvn deploy
    

# Checka ut källkoden från subversion 
Checka ut källkoden från subversion till en lokal katalog, t ex `d:/svn/<projektnamn>/trunk`.
Not: Vi utgår här från att det finns en existerande maven-baserad projektstruktur för systemet, med minst en verksamhetskomponent. Finns inte detta, dvs om systemet är helt nytt, kan ett skelett för en dylik struktur skapas med hjälp av den mall-generereringsplug-in som beskrivs i avsnittet _Skapa nya system och verksamhetskomponenter_ nedan.

# Installation och initial konfiguration av Eclipse för utveckling inom VGR 

För utveckling inom VGR används Eclipse 3.6 tillsammans med ett antal plugins för att underlätta utvecklingen
(För den intresserade finns de olika plugintyperna och dess konfigurering beskrivna i [Anpassningar Eclipse för VGRs utvecklingsmiljö](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anpassningar_av_VGRs_utvecklingsmiljo ))
  1. : Ladda ner Eclipse 3.6 från dess [nedladdningssida](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/heliosr ). 
  1. : Följ [instruktionerna](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anpassningar_av_VGRs_utvecklingsmiljo ) för hur eclipse skall konfigureras.

# Sätta upp systemet i Eclipse 
Målet är att etablera en Eclipse-integration så att Mavens pom-xml-filer kan vara "master" för alla beroenden, men att vi ändå kan använda Eclipse fullt ut, med de handgrepp vi är vana vid. Det finns en [maven-plugin](http://maven.apache.org/plugins/maven-eclipse-plugin/ ) för att generera projektfiler för Eclipse, som används för att integrera maven med Eclipse enligt nedan (i avvaktan på att Eclipse-pluginen [m2eclipse](http://m2eclipse.codehaus.org/ ) skall bli tillräckligt stabil för att kunna användas). Detta innebär att det bara är källkoden plus mavens pom.xml-filer som behöver checkas in i versionshanteringssystemet. 

Efter att integrationen för ett system är genomförd, gäller dock några regler:

  * Projekt-inställningarna (Project Properties) får inte användas för att upprätta beroenden mellan projekt eller till externa bibliotek. Det gäller även Web Tool Platform (WTP)-specifika beroendeinställningar. Detta görs uteslutande genom editering av Mavens pom.xml-filer.
 
  * Maven-bygge måste köras innan något checkas in i versionshanteringssystemet. Det görs enklast genom att köra det "External Tool" i Eclipse som satts upp för just detta ändamål; _Build <Namn på systemet>System_. 

Följ instruktionerna nedan för att integrera ett system i Eclipse. 


## Uppgradera installerad Maven eclipse-plugin 
Kör följande kommando för att säkra att senaste versionen av Mavens eclipse-plugin används framgent. Det är viktigt att göra detta i en tom katalog, exempelvis temp, annars kan projektfiler skrivas över.


    mvn –U eclipse:clean
    


Not: Ovanstående ger felmeddelande eftersom den tomma katalogen saknar pom.xml-fil men det är bara att ignorera eftersom -U flaggan redan har tvingat den senaste versionen av Mavens eclipse-plugin att laddas hem. 

## Definiera en classpath-variabel för maven-repot 
För att eclipse skall hitta alla dependencies som pekas ut i pom.xml-filerna måste man sätta upp en variabel som pekar ut ens lokala maven-repo. Detta behöver göras en gång per workspace. 

Starta Eclipse mot det workspace som kommer att användas för systemet och öppna "Window">"Preferences". Välj "Java">"Build Path">"Classpath Variables". Klicka på "New…" och lägg till variabeln "M2_REPO". Den ska peka ut katalogen `<min hemkatalog>/.m2/repository`

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Utvecklingsmiljo_ClasspathVariables.png)
 
## Sätta upp External Tools för att köra maven-goals inne i Eclipse  
För små, korta projekt kan det vara tillräckligt att köra maven från kommandoprompten. Det är då nödvändigt att komma ihåg att vid varje ändring i en pom.xml-fil ska man köra `mvn eclipse:eclipse` samt göra en refresh i eclipse. Före incheckning skall `mvh clean install` alltid köras. Om du inte vill lägga upp något external tools kan du hoppa till avsnittet _Bygg och skapa eclipse-projektfiler för systemet_.

För större, längre projekt är det dock bra om man kan köra maven inne ifrån eclipse, och det är dessutom önskvärt att maven's goal `eclipse:eclipse` automatiskt körs efter förändringar i pom.xml-filerna (se avsnittet _Skapa en byggkonfigurationer för de importerade projekten_ nedan). Det förstnämnda kan man åstakomma genom följande steg. 

### Definiera en variabel för Maven-programmet 
Denna variabel pekar ut mvn.bat och används längre ned när man skapar en så kallad External Tool för att bygga systemet med hjälp av Maven. 

Öppna "Window" > "Preferences". Välj sedan "Run/Debug">"String Substitution".

Klicka på "New…" och ange följande information i fälten:

*Name:* "maven_exec"

*Value:* Leta upp mvn.bat (Windows) eller mvn (Unix/Linux/Mac). Exempelvis under: `C:\Program\maven\maven-3.0.3\bin\mvn.bat` Not: I Eclipse 3.4 på Mac kan man bara peka ut kataloger mha Browse-knappen, det enklaste då är att peka ut bin-katalogen och sedan manuellt lägga till "\mvn" på slutet.

*Description:* "Maven 3 executable"

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Utvecklingsmiljo_NewStringSubstitution.png)

Tryck på "Ok" för att spara.

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Utvecklingsmiljo_StringSubstitution.png)

### Definiera variabel för system-roten 
Skapa en ny variabel på samma sätt som för _Definiera en variabel för Maven-programmet_, men denna gång med följande värden:

*Name:* namn på systemet

*Value:* Sökvägen till trunk-katalogen.

Denna variabel används också längre fram. 
 
### Lägg upp ett External Tool för att bygga hela systemet 
Välj "Run"->"External Tools"->"External Tools Configurations...". Välj "Program" och klicka på "New":

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Utvecklingsmiljo_ExternalToolsConfigurations.png)

Döp konfigurationen till "Build <namn på systemet> System". Ange "Location" genom att klicka på knappen "Variables..." och välja "maven_exec". Ange "Working Directory" genom att klicka på "Variables" och välja variabeln för system-roten. Ange "clean install" under "Arguments". Tryck på "Apply" för att spara. 

Not: vanligtvis låter vi Eclipse bygga respektive projekt (inkl beroenden) men vill vi bygga artefakter till det lokala maven-repositoriet behöver Mavens bygge köras.  

### Lägg upp ett External Tool för att generera Eclipse-filer 
Syftet med detta External Tool är att det skall genera de eclipse-specifika filer som krävs för att man skall kunna importera ett befintligt system som projekt i eclipse. Det används också när man har uppdaterat i pom.xml-filen för ett befintligt projekt och vill uppdatera eclipse-filerna. 
 
Kopiera "Build <namn på systemet> System"-konfigurationen (högerklicka och välj "Duplicate"), byt namn till "Generate Eclipse Artifacts for <namn på systemet>" och ändra "Arguments" till "eclipse:eclipse". 
 
Växla sedan till fliken "Refresh" och markera kryssrutan "Refresh resources upon completion". Markera därefter alternativet "The folder containing the selected resource". Försäkra dig om att kryssrutan "Recursively include sub-folders" är markerad.
 
Avsluta med "Apply" och "Close".

## Bygg och skapa eclipse-projektfiler för systemet  

Innan vi kan importera några projekt i Eclipse behöver vi bygga med maven och sedan köra Maven-pluginen för att generera upp Eclipse-filer. Detta kan vi göra från kommandopromten eller genom de External Tools vi nyss satt upp:

I Eclipse, klicka på pilen till höger om ikonen för externa verktyg (ikonen är en grön pil med väska). Välj "Build <namn på systemet> System". 
 
Kontrollera i konsolen att allt gått bra. Kör sedan - på samma sätt - "Generate Eclipse Artifacts For <namn på systemet>".

## Importera projekten till Eclipse 
Importera de nya projekten till ditt Eclipse workspace, genom att välja "File"->"Import..." och sedan "General"->"Existing Projects into Workspace". Peka ut "trunk"-katalogen som root directory: `d:\svn\<projektnamn>\trunk`. 
 
Förändra inga projektberoenden, utan tryck "Finish" direkt, istället för "Next".

Efter importen – byt perspektiv till "J2EE", om det inte redan gjorts. 

## Skapa en byggkonfigurationer för de importerade projekten 
När någon av pom.xml-filer ändras vill vi att Eclipse-filerna automatiskt skall genereras om och projekten refreshas. (Not: Enligt ovan kan vi för kortare projekt hoppa över detta steg och istället köra maven manuellt från kommandoprompten efter varje ändring i en pom.xml-fil.) 

Detta åstadkommer vi genom att skapa en byggkonfiguration som anropar den definierade External Tool-konfigurationen vid automatiska byggen. Följande behöver göras på respektive projekt i Eclipse:

  1.  Öppna projektets "Properties", välj "Builders". Klicka på "Import..." och välj "Generate Eclipse Artifacts for <namn på systemet>". Klicka på "Ok". 
  1.  Markera den nyligen skapade buildern och flytta den överst genom att upprepade gånger klicka på "Up". Detta för att builderna ska köras före kompilering. 
  1.  Markera buildern och klicka på "Edit...". Klicka på "Refresh"-fliken. Markera "Refresh resources upon completion". Kryss i "The entire workspace" samt "Recursively include subfolders". 
  1.  Klicka på "Build Options"-fliken. Markera "After a Clean", "During Manual Builds" samt "During auto builds". https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Utvecklingsmiljo_Builder_BuildOptions.png
  1.  Kryssa även i "Specify working set of relevant resources". Klicka på "Specify Resources" och välj projektets pom.xml-fil. Klicka på "Finish". https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Utvecklingsmiljo_Builder_Resources.png
  1.  Klicka på "Apply" för att spara konfigurationen av buildern. 

## Uppsättning av Tomcat (vid utveckling av web applikationer)
Om du inte definierat en Tomcat-server för ditt workspace än, gör det genom att välja File->New->Other…->Server och välj Next. Välj Tomcat v5.5. Välj Next för att komma till "Add and Remove objects", markera <namn på Verksamhetskomponenten>module-web och välj Add. Tryck Finish.
Verifiera att det fungerar genom att högerklicka på <namn på Verksamhetskomponenten>-module-web och välj Run As -> Run on Server. Välj Tomcat-servern och kryssa i "Always use this server when running the project". Klicka på "Finish".

## Uppsättning av Liferay (vid utveckling av portlets)
Instruktioner för att konfigurera Eclipse så att Liferay (portal server) kan användas för portalutveckling klicka på denna länk [Anvisningar_Utvecklingsmilo_Portlet](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Utvecklingsmilo_Portlet ).

## Koppla till Subversion 
Se [  Anvisningar_Verktyg_Subversion.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/Generellt/Konfigurationshantering/Anvisningar_Verktyg_Subversion.doc ) för information om subversion och dess Eclipse-plugin. 

För att koppla alla projekt till subversion: Markera samtliga projekt och högerklicka, välj Team->Share Projects och anslut. Nu får varje projekt som listas under project explorer en repository-ikon på sig. 

# Skapa nya system och verksamhetskomponenter 
För att man snabbt ska komma igång med referensarkitekturen finns Maven-pluginen _javg-template-plugin_. 

Den har goals för att generera upp en skelett-struktur för ett helt nytt system samt för att lägga till en verksamhetskomponent i ett befintligt system. 

Not: javg-template-plugin är speciellt framtagen för referensarkitekturen och specifikt för den miljö och källkodsstruktur som beskrivs i Anvisningar_Källkodsstruktur_Byggsystem.doc.

## Förutsättningar 

Se till att motsvarande inställningar som i [denna mall](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/src/tools/maven-settings/settings.xml ) finns tillgängliga i din settings.xml.

## Skapa ett nytt system 

Följande maven-kommando genererar den översta nivån (system-nivån) i strukturen samt en verksamhetskomponent. Även Subversion-kataloger (trunk etc) skapas. OBS! Kommandot kräver att du gjort [ovan](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Utvecklingsmiljo#Enklare_hantering_av_javg-pluginet ) nämnda ändringar i settings.xml.



    mvn javg-template:svn
    

Först kommer en fråga om projektet är internt eller öppet (open source). Standardvalet är "internt" varför Enter fungerar bra i detta fall. Om ett öppet projekt önskas anges open som val. Som standard hamnar interna projekt i det interna Subversion-repositoryt och på det interna Maven-repositoryt. Öppna projekt versionshanteras som standard på Google Code och Maven-artefakter skickas till Sonatypes Maven-repository-tjänst för öppna projekt. Därifrån kan sedan synkning göras till [Maven Central Repository](http://repo1.maven.org/maven2/se/vgregion ).

     [ input ]  ( input )  Please choose if your project should be hosted internally on VGR or as an open source project at https://github.com/Vastra-Gotalandsregionen/oppna-program/  [ INTERNAL/open ]  ( INTERNAL/open ) :
    

Sedan frågar pluginet efter ett base-package name:

     [ input ]  ( input )  Please enter base package name for system  [ se.vgregion ]  ( se.vgregion ) :
    

Ange ett base-package name t ex `se.vgregion`.
Not: systemnamnet läggs automatiskt till i de genererade pom filerna (`<groupId>`).

Sedan efterfrågas ett namn på det nya systemet (t.ex. webbisar): 

     [ input ]  ( input )  Please enter system name:
    

T ex `webbisar` (se [Anvisningar_Kallkodstruktur](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Kallkodstruktur#Namngivning ) för namngivningsregler).

Till slut efterfrågas namnet på den verksamhetskomponent som per default skapas som en del av strukturen: 

     [ input ]  ( input )  Please enter business component name:
    

T ex `core-bc`.

Verksamhetskomponenten skapas med alla tänkbara moduler/delar. Efter genereringen går det bra att ta bort eventuella delar som inte ska användas, t ex modules/web om det inte ska finnas en web-del.

Efter att ett nytt system har genererats bör system-pommen (pom.xml) på översta nivån inspekteras för att verifiera att sökvägarna till versionshanteringsplatsen (scm-element) och byggda artefakter (distributionManagement-element) stämmer samt att rätt profil (open source-profilen är standard) är aktiverad. Verifiera också att senaste releasade versionen corporate pom filen är utpekad som parent.

*OBSERVERA!*

Om hemligheter ska anges; skapa en fil som heter `security.properties`. Denna ska placeras i modulens `src/main/resources` och `svn:ignore`-flaggan ska sättas innan första incheckningen (svn commit). Skapa även en `security.properties.template` (som ska checkas in) som mall så att man förstår vilka inställningar som förväntas.

## Skapa en verksamhetskomponent i ett befintligt system 

Följande maven-kommando skapar en ny verksamhetskomponent för ett befintligt system.
Skall exekveras i system-nivå katalogen för det befintliga systemet. Den nya verksamhetskomponenten införlivas i byggfilen för det befintliga systemet. OBS! Kommandot kräver att du gjort [ovan](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Utvecklingsmiljo#Enklare_hantering_av_javg-pluginet ) nämnda ändringar i settings.xml.


    mvn javg-template:bc
    

Pluginen kommer att efterfråga ett base-package name:

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Utvecklingsmiljo_Plugin_BasePackagePrompt.png)

Sedan namnet på systemet, vilket måste anges exakt så som det befintliga systemet: 

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Utvecklingsmiljo_Plugin_SystemNamePrompt.png)

Till slut efterfrågas namnet på den nya verksamhetskomponenten: 

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Utvecklingsmiljo_Plugin_BCNamePrompt.png)


Efter skapandet av en ny verksamhetskomponent, kontrollera att versionen på den nya komponenten (default: 1.0-SNAPSHOT) och dess pom.xml parent-relation överensstämmer med det befintliga systemet. 

Verksamhetskomponenten skapas med alla tänkbara moduler/delar. Efter genereringen går det bra att ta bort eventuella delar som inte ska användas, t ex modules/web om det inte ska finnas en web-del.

Se ovan för hur en ny komponent importeras i Eclipse. 

#Vidare läsning
## Versionshantering av artefakter 
Beskrivs i [ Anvisningar_Konfigurationshantering.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/Generellt/Konfigurationshantering/Anvisningar_Konfigurationshantering.doc ).
## Generering av SNAPSHOT-artefakter 
Beskrivs i  [ Anvisningar_Beroenden_Mellan_Komponenter ]  ( Anvisningar_Beroenden_Mellan_Komponenter )  och [  Anvisningar_Kontinuerlig_Integration.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/JavaEE/Anvisningar_Kontinuerlig_Integration.doc ).
## Bygg- och Releasehantering av artefakter 
Beskrivs  [ här ]  ( här ) (Bygganvisningar_Oppna_Program).
