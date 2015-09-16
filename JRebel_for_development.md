


# Introduction 

JRebel �r ett verktyg som f�rb�ttrar m�jligheten att hotswappa kod och Jsp filer utan att beh�va starta om servern.
JRebel �r ett proprerit�rt verktyg, men n�r man jobbar med �ppenk�llkods projekt g�r det att ans�ka om en tidsbegr�nsad license. 

# Liferay-Tomcat 

Starta en instans av Liferay med debug port konfigurerad och jrebels javaagent utpekad.

WINDOWS:
  * SET JPDA_OPTS#-javaagent:C:\path\to\local\jrebel\jrebel.jar -Xdebug -Xrunjdwp:transportdt_socket,address#8001,suspendn,server=y
  * catalina jpda start

# Maven 

L�gg till JRebel's maven plugin i de projekt som skall hotswap'as, tex. portlet och webapp -modulerna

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
     
    
Zeroturnarounds repo beh�ver anges ocks� s� att Maven hittar plugin'en.

# JRebel 

  * Ladda ner och installera JRebel och f�lj konfigurations instruktionerna.
  * Det finns plugin's till b�de IntelliJ och Eclipse - det �r bara att f�lja instruktionerna f�r hur milj�n skall modifieras (det �r inte mycket som beh�ver �ndras)

# IntelliJ 

Skapa en remote server konfiguration som kopplar mot Lifray-Tomcat servern:
  * Tomcat Server/Remote
  * L�gg till en Applications server - peka ut din lokala Liferay-Tomcat katalog
  * Under Startup/Connection pekas jrebel.jar ut (detta g�rs automatiskt av JRebel-IntelliJ plugin'en) 
  * och peka ut samma debugport som Liferay servern startas med.

# Eclipse 

TBD. (N�n som k�r Eclipse f�r skriva detta)

# K�ra 

  * Nu �r Liferay konfigurerad att k�ra i debug l�ge och lyssnar p� en port.
  * Maven bygget skapar en konfigurationsfil som hj�lper JRebel med vad som skall hotswapas.
  * Utvecklings milj�n har en k�rbar remote konfig som kan koppla upp sig mot debugporten.

S�:
  * Starta servern
  * Koppla upp mot debug porten (IntelliJ: K�r "Debug with JRebel")
  * N�r java kod �ndras - bygg om kod filen
  * N�r Jsp filer �ndras r�cker det att spara

F�rsta g�ngen deployas projektet som vanligt - packa war fil och droppa i deploy katalogen.
