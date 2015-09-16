

#Att inf�ra corporate-pommen - dvs viss gemensam byggkonfiguration

F�rutom att l�gga till corporate-pommen (enligt nedan) �r det �ven klokt att ta bort on�dig konfiguration som redan finns i common-pommen.

F�r att bygga ett internt projekt s� kr�vs det att man anv�nder internal-profilen: -Pinternal. Annars anv�nds open som default.

L�gg till f�ljande i den system-pom som anv�nds:


      <parent>
        <groupId>se.vgregion.common</groupId>
        <artifactId>profile</artifactId>
        <version>1.4</version>
      </parent>
    

+ en av f�ljande:

�ppna projekt:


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
Ligger [h�r](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/maven/se/vgregion/common/profile/1.4/profile-1.4.pom ) (med viss reservation f�r versions-delen av URL:en). "K�llkoden" f�r denna pom finns [h�r](https://github.com/Vastra-Gotalandsregionen//oppna-program-commons/source/browse/corporate-pom/trunk/pom.xml ).

##Mer om system-pommen
System-pommen skapas av javg-pluginet direkt under "trunk" och vid generering av nya projekt l�ggs common-pommen till automatiskt. F�r mer information om system-pommen, se referensarkitekturens wiki (l�mplig startpunkt kan vara exempelvis https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Kallkodstruktur)
F�r att redigera den system-pom som javg-pluginet genererar, checka ut oppna-program och redigera/commita:
reference-architecture/trunk/src/tools/maven-plugins/javg-template-plugin/src/main/template/__svn_repo/trunk/pom.xml
