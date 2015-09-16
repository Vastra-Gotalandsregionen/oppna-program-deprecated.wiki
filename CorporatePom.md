

#Att införa corporate-pommen - dvs viss gemensam byggkonfiguration

Förutom att lägga till corporate-pommen (enligt nedan) är det även klokt att ta bort onödig konfiguration som redan finns i common-pommen.

För att bygga ett internt projekt så krävs det att man använder internal-profilen: -Pinternal. Annars används open som default.

Lägg till följande i den system-pom som används:


      <parent>
        <groupId>se.vgregion.common</groupId>
        <artifactId>profile</artifactId>
        <version>1.4</version>
      </parent>
    

+ en av följande:

öppna projekt:


    <repositories>
        <repository>
          <id>oppnaprogram</id>
          <url>https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/maven<
        </repository>
     </repositories>
    

interna projekt:


    <repositories>
            <repository>
              <id>central</id>
              <name>vgr internal repo</name>
              <url>http://portalutv.vgregion.se/nexus/content/groups/all<
            </repository>
    </repositories>
    

##Mer om corporate-pommen
Ligger [här](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/maven/se/vgregion/common/profile/1.4/profile-1.4.pom ) (med viss reservation för versions-delen av URL:en). "Källkoden" för denna pom finns [här](https://github.com/Vastra-Gotalandsregionen//oppna-program-commons/source/browse/corporate-pom/trunk/pom.xml ).

##Mer om system-pommen
System-pommen skapas av javg-pluginet direkt under "trunk" och vid generering av nya projekt läggs common-pommen till automatiskt. För mer information om system-pommen, se referensarkitekturens wiki (lämplig startpunkt kan vara exempelvis https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Kallkodstruktur)
För att redigera den system-pom som javg-pluginet genererar, checka ut oppna-program och redigera/commita:
reference-architecture/trunk/src/tools/maven-plugins/javg-template-plugin/src/main/template/__svn_repo/trunk/pom.xml
