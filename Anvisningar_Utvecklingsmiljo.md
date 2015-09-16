




# Inneh�ll 


* Inneh�ll 
* Introduktion 
 * Referenser 
* Installation och upps�ttning av Maven 
 * Installation av Maven 
 * Konfiguration 
 * Maven snabbstart 
  * Baskommandon 
* Checka ut k�llkoden fr�n subversion 
* Installation och initial konfiguration av Eclipse f�r utveckling inom VGR 
* S�tta upp systemet i Eclipse 
 * Uppgradera installerad Maven eclipse-plugin 
 * Definiera en classpath-variabel f�r maven-repot 
 * S�tta upp External Tools f�r att k�ra maven-goals inne i Eclipse 
  * Definiera en variabel f�r Maven-programmet 
  * Definiera variabel f�r system-roten 
  * L�gg upp ett External Tool f�r att bygga hela systemet 
  * L�gg upp ett External Tool f�r att generera Eclipse-filer 
 * Bygg och skapa eclipse-projektfiler f�r systemet 
 * Importera projekten till Eclipse 
 * Skapa en byggkonfigurationer f�r de importerade projekten 
 * Upps�ttning av Tomcat (vid utveckling av web applikationer)
 * Upps�ttning av Liferay (vid utveckling av portlets)
 * Koppla till Subversion 
* Skapa nya system och verksamhetskomponenter 
 * F�ruts�ttningar 
 * Skapa ett nytt system 
 * Skapa en verksamhetskomponent i ett befintligt system 
*Vidare l�sning
 * Versionshantering av artefakter 
 * Generering av SNAPSHOT-artefakter 
 * Bygg- och Releasehantering av artefakter 

# Introduktion 
H�r beskrivs hur man praktiskt kommer ig�ng med referensarkitekturen, inklusive hur man s�tter upp sin utvecklingsmilj� f�r att kunna utveckla och bygga ett system baserat p� referensarkitekturen (RA) med en eller flera verksamhetskomponenter samt hur den RA-specifika maven-pluginen kan anv�ndas f�r att generera nya system och verksamhetskomponenter.

Denna beskrivning inneh�ller fr�mst s�dant som �r specifikt f�r referensarkitekturen och dess k�llkodsstruktur. Det �r inte en generell introduktion till [Maven](http://maven.apache.org ) eller [Eclipse](http://www.eclipse.org ).

## Referenser 
  * [Maven](http://maven.apache.org )
  *  [ Anvisningar_Kallkodstruktur ]  ( Anvisningar_Kallkodstruktur ) 
  *  [ Anvisningar_Beroenden_Mellan_Komponenter ]  ( Anvisningar_Beroenden_Mellan_Komponenter ) 
  * [  Anvisningar_Kontinuerlig_Integration.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/JavaEE/Anvisningar_Kontinuerlig_Integration.doc )
  * [ Anvisningar_Konfigurationshantering.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/Generellt/Konfigurationshantering/Anvisningar_Konfigurationshantering.doc )
  * [  Anvisningar_Verktyg_Subversion.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/Generellt/Konfigurationshantering/Anvisningar_Verktyg_Subversion.doc )
  * [Eclipse](http://www.eclipse.org )
  * [Maven Eclipse-plug-in](http://maven.apache.org/plugins/maven-eclipse-plugin/ )

# Installation och upps�ttning av Maven 

Som byggsystem f�r RA-system anv�nds Maven (maven-3.0.3 eller senare). F�ljande sektion beskriver kort hur man installerar och kommer ig�ng med Maven. Har du redan Maven installerat kan du hoppa till stycket, _Konfiguration_. 

## Installation av Maven 
G�r en standardinstallation enligt [Maven dokumentationen](http://maven.apache.org ). I korthet inneb�r det:
  1. 	ladda ned en distribution fr�n [Maven](http://maven.apache.org ) (t.ex. maven-3.0.3-bin.zip)
  1. 	packa upp den (i t ex "C:\program", packa inte upp den i en s�kv�g som inneh�ller mellanslag som t ex "C:\Program Files")
  1. 	l�gg till bin-biblioteket till operativsystemets path-variabel
  1. 	verifiera att variabeln JAVA_HOME �r satt (Maven kr�ver ett installerat JDK)  t ex C:\program\jdk1.5.0_08 eller senare.
  1. 	testa installationen med 

    mvn -verify
     
Om allt g�tt v�l, blir resultatet blir en utskriven lista med versionsnummer f�r Maven, Java VM och operativsystem.

## Konfiguration 

B�rja med att placera filen [settings.xml](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/src/tools/maven-settings/settings.xml ) i:
`$USER_HOME/.m2/`
vilket under WindowsXP blir:
`C:\Documents and Settings\<USERNAME>\.m2`
I denna Maven-konfiguration finns inst�llningar f�r att kunna ladda upp Maven-artefakter p� internt och publikt Maven-repository. Det finns �ven en profil som beh�vs f�r interna projekt f�r att hitta det interna Maven-repositoryt.

Om du utvecklar ett �ppet projekt utanf�r VGRs n�t �r det n�dv�ndigt att inaktivera profilen vgr-internal, antingen genom att kommentera bort den i settings.xml eller genom att ange parametern '-P -vgr-internal' vid varje bygge. Profilen vgr-internal g�r att VGRs interna Maven-proxy anv�nds.

## Maven snabbstart 
### Baskommandon 
H�r �r en kort beskrivning av de vanligaste kommandon som ges till Maven (utf�ras i samma bibliotek som den pom.xml fil som ska anv�ndas):
Vanligaste anv�ndningen �r att kombinera dessa argument ("goal" i Maven terminologi):


    mvn clean install
    


*clean*: tar bort gamla byggartefakter.

    mvn clean
    

*install*: bygg artefakter och installera i det lokala Maven-repositoriet.

    mvn install
    


*deploy*: deploya artefakter och installera i det centrala Maven-repositoriet (default till ett svn-baserat repo mha wagon-svn, se _Konfiguration_ ovan).

    mvn deploy
    

# Checka ut k�llkoden fr�n subversion 
Checka ut k�llkoden fr�n subversion till en lokal katalog, t ex `d:/svn/<projektnamn>/trunk`.
Not: Vi utg�r h�r fr�n att det finns en existerande maven-baserad projektstruktur f�r systemet, med minst en verksamhetskomponent. Finns inte detta, dvs om systemet �r helt nytt, kan ett skelett f�r en dylik struktur skapas med hj�lp av den mall-generereringsplug-in som beskrivs i avsnittet _Skapa nya system och verksamhetskomponenter_ nedan.

# Installation och initial konfiguration av Eclipse f�r utveckling inom VGR 

F�r utveckling inom VGR anv�nds Eclipse 3.6 tillsammans med ett antal plugins f�r att underl�tta utvecklingen
(F�r den intresserade finns de olika plugintyperna och dess konfigurering beskrivna i [Anpassningar Eclipse f�r VGRs utvecklingsmilj�](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anpassningar_av_VGRs_utvecklingsmiljo ))
  1. : Ladda ner Eclipse 3.6 fr�n dess [nedladdningssida](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/heliosr ). 
  1. : F�lj [instruktionerna](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anpassningar_av_VGRs_utvecklingsmiljo ) f�r hur eclipse skall konfigureras.

# S�tta upp systemet i Eclipse 
M�let �r att etablera en Eclipse-integration s� att Mavens pom-xml-filer kan vara "master" f�r alla beroenden, men att vi �nd� kan anv�nda Eclipse fullt ut, med de handgrepp vi �r vana vid. Det finns en [maven-plugin](http://maven.apache.org/plugins/maven-eclipse-plugin/ ) f�r att generera projektfiler f�r Eclipse, som anv�nds f�r att integrera maven med Eclipse enligt nedan (i avvaktan p� att Eclipse-pluginen [m2eclipse](http://m2eclipse.codehaus.org/ ) skall bli tillr�ckligt stabil f�r att kunna anv�ndas). Detta inneb�r att det bara �r k�llkoden plus mavens pom.xml-filer som beh�ver checkas in i versionshanteringssystemet. 

Efter att integrationen f�r ett system �r genomf�rd, g�ller dock n�gra regler:

  * Projekt-inst�llningarna (Project Properties) f�r inte anv�ndas f�r att uppr�tta beroenden mellan projekt eller till externa bibliotek. Det g�ller �ven Web Tool Platform (WTP)-specifika beroendeinst�llningar. Detta g�rs uteslutande genom editering av Mavens pom.xml-filer.
 
  * Maven-bygge m�ste k�ras innan n�got checkas in i versionshanteringssystemet. Det g�rs enklast genom att k�ra det "External Tool" i Eclipse som satts upp f�r just detta �ndam�l; _Build <Namn p� systemet>System_. 

F�lj instruktionerna nedan f�r att integrera ett system i Eclipse. 


## Uppgradera installerad Maven eclipse-plugin 
K�r f�ljande kommando f�r att s�kra att senaste versionen av Mavens eclipse-plugin anv�nds framgent. Det �r viktigt att g�ra detta i en tom katalog, exempelvis temp, annars kan projektfiler skrivas �ver.


    mvn �U eclipse:clean
    


Not: Ovanst�ende ger felmeddelande eftersom den tomma katalogen saknar pom.xml-fil men det �r bara att ignorera eftersom -U flaggan redan har tvingat den senaste versionen av Mavens eclipse-plugin att laddas hem. 

## Definiera en classpath-variabel f�r maven-repot 
F�r att eclipse skall hitta alla dependencies som pekas ut i pom.xml-filerna m�ste man s�tta upp en variabel som pekar ut ens lokala maven-repo. Detta beh�ver g�ras en g�ng per workspace. 

Starta Eclipse mot det workspace som kommer att anv�ndas f�r systemet och �ppna "Window">"Preferences". V�lj "Java">"Build Path">"Classpath Variables". Klicka p� "New�" och l�gg till variabeln "M2_REPO". Den ska peka ut katalogen `<min hemkatalog>/.m2/repository`

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Utvecklingsmiljo_ClasspathVariables.png)
 
## S�tta upp External Tools f�r att k�ra maven-goals inne i Eclipse  
F�r sm�, korta projekt kan det vara tillr�ckligt att k�ra maven fr�n kommandoprompten. Det �r d� n�dv�ndigt att komma ih�g att vid varje �ndring i en pom.xml-fil ska man k�ra `mvn eclipse:eclipse` samt g�ra en refresh i eclipse. F�re incheckning skall `mvh clean install` alltid k�ras. Om du inte vill l�gga upp n�got external tools kan du hoppa till avsnittet _Bygg och skapa eclipse-projektfiler f�r systemet_.

F�r st�rre, l�ngre projekt �r det dock bra om man kan k�ra maven inne ifr�n eclipse, och det �r dessutom �nskv�rt att maven's goal `eclipse:eclipse` automatiskt k�rs efter f�r�ndringar i pom.xml-filerna (se avsnittet _Skapa en byggkonfigurationer f�r de importerade projekten_ nedan). Det f�rstn�mnda kan man �stakomma genom f�ljande steg. 

### Definiera en variabel f�r Maven-programmet 
Denna variabel pekar ut mvn.bat och anv�nds l�ngre ned n�r man skapar en s� kallad External Tool f�r att bygga systemet med hj�lp av Maven. 

�ppna "Window" > "Preferences". V�lj sedan "Run/Debug">"String Substitution".

Klicka p� "New�" och ange f�ljande information i f�lten:

*Name:* "maven_exec"

*Value:* Leta upp mvn.bat (Windows) eller mvn (Unix/Linux/Mac). Exempelvis under: `C:\Program\maven\maven-3.0.3\bin\mvn.bat` Not: I Eclipse 3.4 p� Mac kan man bara peka ut kataloger mha Browse-knappen, det enklaste d� �r att peka ut bin-katalogen och sedan manuellt l�gga till "\mvn" p� slutet.

*Description:* "Maven 3 executable"

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Utvecklingsmiljo_NewStringSubstitution.png)

Tryck p� "Ok" f�r att spara.

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Utvecklingsmiljo_StringSubstitution.png)

### Definiera variabel f�r system-roten 
Skapa en ny variabel p� samma s�tt som f�r _Definiera en variabel f�r Maven-programmet_, men denna g�ng med f�ljande v�rden:

*Name:* namn p� systemet

*Value:* S�kv�gen till trunk-katalogen.

Denna variabel anv�nds ocks� l�ngre fram. 
 
### L�gg upp ett External Tool f�r att bygga hela systemet 
V�lj "Run"->"External Tools"->"External Tools Configurations...". V�lj "Program" och klicka p� "New":

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Utvecklingsmiljo_ExternalToolsConfigurations.png)

D�p konfigurationen till "Build <namn p� systemet> System". Ange "Location" genom att klicka p� knappen "Variables..." och v�lja "maven_exec". Ange "Working Directory" genom att klicka p� "Variables" och v�lja variabeln f�r system-roten. Ange "clean install" under "Arguments". Tryck p� "Apply" f�r att spara. 

Not: vanligtvis l�ter vi Eclipse bygga respektive projekt (inkl beroenden) men vill vi bygga artefakter till det lokala maven-repositoriet beh�ver Mavens bygge k�ras.  

### L�gg upp ett External Tool f�r att generera Eclipse-filer 
Syftet med detta External Tool �r att det skall genera de eclipse-specifika filer som kr�vs f�r att man skall kunna importera ett befintligt system som projekt i eclipse. Det anv�nds ocks� n�r man har uppdaterat i pom.xml-filen f�r ett befintligt projekt och vill uppdatera eclipse-filerna. 
 
Kopiera "Build <namn p� systemet> System"-konfigurationen (h�gerklicka och v�lj "Duplicate"), byt namn till "Generate Eclipse Artifacts for <namn p� systemet>" och �ndra "Arguments" till "eclipse:eclipse". 
 
V�xla sedan till fliken "Refresh" och markera kryssrutan "Refresh resources upon completion". Markera d�refter alternativet "The folder containing the selected resource". F�rs�kra dig om att kryssrutan "Recursively include sub-folders" �r markerad.
 
Avsluta med "Apply" och "Close".

## Bygg och skapa eclipse-projektfiler f�r systemet  

Innan vi kan importera n�gra projekt i Eclipse beh�ver vi bygga med maven och sedan k�ra Maven-pluginen f�r att generera upp Eclipse-filer. Detta kan vi g�ra fr�n kommandopromten eller genom de External Tools vi nyss satt upp:

I Eclipse, klicka p� pilen till h�ger om ikonen f�r externa verktyg (ikonen �r en gr�n pil med v�ska). V�lj "Build <namn p� systemet> System". 
 
Kontrollera i konsolen att allt g�tt bra. K�r sedan - p� samma s�tt - "Generate Eclipse Artifacts For <namn p� systemet>".

## Importera projekten till Eclipse 
Importera de nya projekten till ditt Eclipse workspace, genom att v�lja "File"->"Import..." och sedan "General"->"Existing Projects into Workspace". Peka ut "trunk"-katalogen som root directory: `d:\svn\<projektnamn>\trunk`. 
 
F�r�ndra inga projektberoenden, utan tryck "Finish" direkt, ist�llet f�r "Next".

Efter importen � byt perspektiv till "J2EE", om det inte redan gjorts. 

## Skapa en byggkonfigurationer f�r de importerade projekten 
N�r n�gon av pom.xml-filer �ndras vill vi att Eclipse-filerna automatiskt skall genereras om och projekten refreshas. (Not: Enligt ovan kan vi f�r kortare projekt hoppa �ver detta steg och ist�llet k�ra maven manuellt fr�n kommandoprompten efter varje �ndring i en pom.xml-fil.) 

Detta �stadkommer vi genom att skapa en byggkonfiguration som anropar den definierade External Tool-konfigurationen vid automatiska byggen. F�ljande beh�ver g�ras p� respektive projekt i Eclipse:

  1.  �ppna projektets "Properties", v�lj "Builders". Klicka p� "Import..." och v�lj "Generate Eclipse Artifacts for <namn p� systemet>". Klicka p� "Ok". 
  1.  Markera den nyligen skapade buildern och flytta den �verst genom att upprepade g�nger klicka p� "Up". Detta f�r att builderna ska k�ras f�re kompilering. 
  1.  Markera buildern och klicka p� "Edit...". Klicka p� "Refresh"-fliken. Markera "Refresh resources upon completion". Kryss i "The entire workspace" samt "Recursively include subfolders". 
  1.  Klicka p� "Build Options"-fliken. Markera "After a Clean", "During Manual Builds" samt "During auto builds". https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Utvecklingsmiljo_Builder_BuildOptions.png
  1.  Kryssa �ven i "Specify working set of relevant resources". Klicka p� "Specify Resources" och v�lj projektets pom.xml-fil. Klicka p� "Finish". https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Utvecklingsmiljo_Builder_Resources.png
  1.  Klicka p� "Apply" f�r att spara konfigurationen av buildern. 

## Upps�ttning av Tomcat (vid utveckling av web applikationer)
Om du inte definierat en Tomcat-server f�r ditt workspace �n, g�r det genom att v�lja File->New->Other�->Server och v�lj Next. V�lj Tomcat v5.5. V�lj Next f�r att komma till "Add and Remove objects", markera <namn p� Verksamhetskomponenten>module-web och v�lj Add. Tryck Finish.
Verifiera att det fungerar genom att h�gerklicka p� <namn p� Verksamhetskomponenten>-module-web och v�lj Run As -> Run on Server. V�lj Tomcat-servern och kryssa i "Always use this server when running the project". Klicka p� "Finish".

## Upps�ttning av Liferay (vid utveckling av portlets)
Instruktioner f�r att konfigurera Eclipse s� att Liferay (portal server) kan anv�ndas f�r portalutveckling klicka p� denna l�nk [Anvisningar_Utvecklingsmilo_Portlet](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Utvecklingsmilo_Portlet ).

## Koppla till Subversion 
Se [  Anvisningar_Verktyg_Subversion.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/Generellt/Konfigurationshantering/Anvisningar_Verktyg_Subversion.doc ) f�r information om subversion och dess Eclipse-plugin. 

F�r att koppla alla projekt till subversion: Markera samtliga projekt och h�gerklicka, v�lj Team->Share Projects och anslut. Nu f�r varje projekt som listas under project explorer en repository-ikon p� sig. 

# Skapa nya system och verksamhetskomponenter 
F�r att man snabbt ska komma ig�ng med referensarkitekturen finns Maven-pluginen _javg-template-plugin_. 

Den har goals f�r att generera upp en skelett-struktur f�r ett helt nytt system samt f�r att l�gga till en verksamhetskomponent i ett befintligt system. 

Not: javg-template-plugin �r speciellt framtagen f�r referensarkitekturen och specifikt f�r den milj� och k�llkodsstruktur som beskrivs i Anvisningar_K�llkodsstruktur_Byggsystem.doc.

## F�ruts�ttningar 

Se till att motsvarande inst�llningar som i [denna mall](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/src/tools/maven-settings/settings.xml ) finns tillg�ngliga i din settings.xml.

## Skapa ett nytt system 

F�ljande maven-kommando genererar den �versta niv�n (system-niv�n) i strukturen samt en verksamhetskomponent. �ven Subversion-kataloger (trunk etc) skapas. OBS! Kommandot kr�ver att du gjort [ovan](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Utvecklingsmiljo#Enklare_hantering_av_javg-pluginet ) n�mnda �ndringar i settings.xml.



    mvn javg-template:svn
    

F�rst kommer en fr�ga om projektet �r internt eller �ppet (open source). Standardvalet �r "internt" varf�r Enter fungerar bra i detta fall. Om ett �ppet projekt �nskas anges open som val. Som standard hamnar interna projekt i det interna Subversion-repositoryt och p� det interna Maven-repositoryt. �ppna projekt versionshanteras som standard p� Google Code och Maven-artefakter skickas till Sonatypes Maven-repository-tj�nst f�r �ppna projekt. D�rifr�n kan sedan synkning g�ras till [Maven Central Repository](http://repo1.maven.org/maven2/se/vgregion ).

     [ input ]  ( input )  Please choose if your project should be hosted internally on VGR or as an open source project at https://github.com/Vastra-Gotalandsregionen/oppna-program/  [ INTERNAL/open ]  ( INTERNAL/open ) :
    

Sedan fr�gar pluginet efter ett base-package name:

     [ input ]  ( input )  Please enter base package name for system  [ se.vgregion ]  ( se.vgregion ) :
    

Ange ett base-package name t ex `se.vgregion`.
Not: systemnamnet l�ggs automatiskt till i de genererade pom filerna (`<groupId>`).

Sedan efterfr�gas ett namn p� det nya systemet (t.ex. webbisar): 

     [ input ]  ( input )  Please enter system name:
    

T ex `webbisar` (se [Anvisningar_Kallkodstruktur](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Kallkodstruktur#Namngivning ) f�r namngivningsregler).

Till slut efterfr�gas namnet p� den verksamhetskomponent som per default skapas som en del av strukturen: 

     [ input ]  ( input )  Please enter business component name:
    

T ex `core-bc`.

Verksamhetskomponenten skapas med alla t�nkbara moduler/delar. Efter genereringen g�r det bra att ta bort eventuella delar som inte ska anv�ndas, t ex modules/web om det inte ska finnas en web-del.

Efter att ett nytt system har genererats b�r system-pommen (pom.xml) p� �versta niv�n inspekteras f�r att verifiera att s�kv�garna till versionshanteringsplatsen (scm-element) och byggda artefakter (distributionManagement-element) st�mmer samt att r�tt profil (open source-profilen �r standard) �r aktiverad. Verifiera ocks� att senaste releasade versionen corporate pom filen �r utpekad som parent.

*OBSERVERA!*

Om hemligheter ska anges; skapa en fil som heter `security.properties`. Denna ska placeras i modulens `src/main/resources` och `svn:ignore`-flaggan ska s�ttas innan f�rsta incheckningen (svn commit). Skapa �ven en `security.properties.template` (som ska checkas in) som mall s� att man f�rst�r vilka inst�llningar som f�rv�ntas.

## Skapa en verksamhetskomponent i ett befintligt system 

F�ljande maven-kommando skapar en ny verksamhetskomponent f�r ett befintligt system.
Skall exekveras i system-niv� katalogen f�r det befintliga systemet. Den nya verksamhetskomponenten inf�rlivas i byggfilen f�r det befintliga systemet. OBS! Kommandot kr�ver att du gjort [ovan](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Utvecklingsmiljo#Enklare_hantering_av_javg-pluginet ) n�mnda �ndringar i settings.xml.


    mvn javg-template:bc
    

Pluginen kommer att efterfr�ga ett base-package name:

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Utvecklingsmiljo_Plugin_BasePackagePrompt.png)

Sedan namnet p� systemet, vilket m�ste anges exakt s� som det befintliga systemet: 

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Utvecklingsmiljo_Plugin_SystemNamePrompt.png)

Till slut efterfr�gas namnet p� den nya verksamhetskomponenten: 

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Utvecklingsmiljo_Plugin_BCNamePrompt.png)


Efter skapandet av en ny verksamhetskomponent, kontrollera att versionen p� den nya komponenten (default: 1.0-SNAPSHOT) och dess pom.xml parent-relation �verensst�mmer med det befintliga systemet. 

Verksamhetskomponenten skapas med alla t�nkbara moduler/delar. Efter genereringen g�r det bra att ta bort eventuella delar som inte ska anv�ndas, t ex modules/web om det inte ska finnas en web-del.

Se ovan f�r hur en ny komponent importeras i Eclipse. 

#Vidare l�sning
## Versionshantering av artefakter 
Beskrivs i [ Anvisningar_Konfigurationshantering.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/Generellt/Konfigurationshantering/Anvisningar_Konfigurationshantering.doc ).
## Generering av SNAPSHOT-artefakter 
Beskrivs i  [ Anvisningar_Beroenden_Mellan_Komponenter ]  ( Anvisningar_Beroenden_Mellan_Komponenter )  och [  Anvisningar_Kontinuerlig_Integration.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/JavaEE/Anvisningar_Kontinuerlig_Integration.doc ).
## Bygg- och Releasehantering av artefakter 
Beskrivs  [ h�r ]  ( h�r ) (Bygganvisningar_Oppna_Program).
