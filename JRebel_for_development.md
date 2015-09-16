


# Introduction 

JRebel är ett verktyg som förbättrar möjligheten att hotswappa kod och Jsp filer utan att behöva starta om servern.
JRebel är ett propreritärt verktyg, men när man jobbar med öppenkällkods projekt går det att ansöka om en tidsbegränsad license. 

# Liferay-Tomcat 

Starta en instans av Liferay med debug port konfigurerad och jrebels javaagent utpekad.

WINDOWS:
  * SET JPDA_OPTS#-javaagent:C:\path\to\local\jrebel\jrebel.jar -Xdebug -Xrunjdwp:transportdt_socket,address#8001,suspendn,server=y
  * catalina jpda start

# Maven 

Lägg till JRebel's maven plugin i de projekt som skall hotswap'as, tex. portlet och webapp -modulerna

      <build>
        ...
        <plugins>
          ...
          <plugin>
            <groupId>org.zeroturnaround</groupId>
            <artifactId>jrebel-maven-plugin</artifactId>
            <version>1.0.7</version>
            <executions>
              <execution>
                <id>generate-rebel-xml</id>
                <phase>process-resources</phase>
                <goals>
                  <goal>generate</goal>
                </goals>
              </execution>
            </executions>
          </plugin>
        </plugins>
      </build>
     
    
Zeroturnarounds repo behöver anges också så att Maven hittar plugin'en.

# JRebel 

  * Ladda ner och installera JRebel och följ konfigurations instruktionerna.
  * Det finns plugin's till både IntelliJ och Eclipse - det är bara att följa instruktionerna för hur miljön skall modifieras (det är inte mycket som behöver ändras)

# IntelliJ 

Skapa en remote server konfiguration som kopplar mot Lifray-Tomcat servern:
  * Tomcat Server/Remote
  * Lägg till en Applications server - peka ut din lokala Liferay-Tomcat katalog
  * Under Startup/Connection pekas jrebel.jar ut (detta görs automatiskt av JRebel-IntelliJ plugin'en) 
  * och peka ut samma debugport som Liferay servern startas med.

# Eclipse 

TBD. (Nån som kör Eclipse får skriva detta)

# Köra 

  * Nu är Liferay konfigurerad att köra i debug läge och lyssnar på en port.
  * Maven bygget skapar en konfigurationsfil som hjälper JRebel med vad som skall hotswapas.
  * Utvecklings miljön har en körbar remote konfig som kan koppla upp sig mot debugporten.

Så:
  * Starta servern
  * Koppla upp mot debug porten (IntelliJ: Kör "Debug with JRebel")
  * När java kod ändras - bygg om kod filen
  * När Jsp filer ändras räcker det att spara

Första gången deployas projektet som vanligt - packa war fil och droppa i deploy katalogen.
