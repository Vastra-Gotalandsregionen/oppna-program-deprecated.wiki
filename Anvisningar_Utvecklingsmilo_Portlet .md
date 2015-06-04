 #summary Sätta upp sin RA-baserade utvecklingsmiljö för portlets.


# Innehåll 

 * summary Sätta upp sin RA-baserade utvecklingsmiljö för portlets.
 * Innehåll
 * Introduktion
  * Referenser
 * Förutsättningar
 * Installation och konfiguration av Liferay i Eclipse
 * : Börja med att ladda ner [Liferay](http://sourceforge.net/projects/lportal/files/Liferay%20Portal/liferay-portal-tomcat-6.0-5.2.3.zip) och packa upp under exempelvis c:Program
 * : Öppna ditt portletprojekt i Eclipse.
 * : Välj File -> New -> Other...
 * : Välj Server -> Server och tryck Next
 * : Välj Apache -> Tomcat v6.0 Server
 * : Fyll i Server name: 'Liferay v6.0.6 on Tomcat v6.0 Server at localhost' och tryck Next. ![](http://oppna-program.googlecode.com/svn/wiki/bilder/RA/Anvisningar_Utvecklingsmiljo_define_liferay_server_steg1.jpg "")
 * : Tryck Browse och välj LIFERAY_HOMEtomcat-6.0.18 (T.ex C:Programliferay-portal-6.0.6tomcat-6.0.29). Tryck Add...  ![](http://oppna-program.googlecode.com/svn/wiki/bilder/RA/Anvisningar_Utvecklingsmiljo_define_liferay_server_steg2.jpg "")
 * : Tryck Finish
 * : Det kommer nu att dyka upp en server i server-vyn. Dubbelklicka på den för att öppna server-konfigurationen.
 * : Under Server Locations välj ’Use Tomcat installation’
 * : Under Server Locations -> Deploy path ändra till webapps
 * : Under Timeouts -> Start (in seconds) ändra till 900  ![](http://oppna-program.googlecode.com/svn/wiki/bilder/RA/Anvisningar_Utvecklingsmiljo_define_liferay_server_steg3.jpg "")
 * : Tryck Ctrl + S för att spara
 * : Starta den definierade servern i Eclipse, detta för att en Run configuration skall skapas
 * : Stoppa servern
 * : Under General Information välj 'Open launch configuration'
 * : Under Arguments -> VM Arguments
 * : Säkerställ att följande argument finns definierade (modifiera sökvägarna efter installation): -Dfile.encodingUTF8 -Dorg.apache.catalina.loader.WebappClassLoader.ENABLE_CLEAR_REFERENCESfalse -Djava.util.logging.managerorg.apache.juli.ClassLoaderLogManager -Djava.security.auth.login.config"C:Program Filesliferay-portal-6.0.6tomcat-6.0.29confjaas.config" -Djava.util.logging.config.file"C:Program Filesliferay-portal-6.0.6tomcat-6.0.29conflogging.properties" -Djava.io.tmpdir"C:Program Filesliferay-portal-6.0.6tomcat-6.0.29temp" -Dexternal-properties"C:Program Filesliferay-portal-6.0.6portal-ide.properties" -Dcatalina.base"C:Program Filesliferay-portal-6.0.6tomcat-6.0.29" -Dcatalina.home"C:Program Filesliferay-portal-6.0.6tomcat-6.0.29" -Dwtp.deploy"C:Program Filesliferay-portal-6.0.6tomcat-6.0.29webapps" -Djava.endorsed.dirs"C:Program Filesliferay-portal-6.0.6tomcat-6.0.29endorsed" -Xmx1024m -XX:MaxPermSize256m -Duser.timezoneEurope/Stockholm -XX:+UseConcMarkSweepGC -XX:+CMSClassUnloadingEnabled
 * : Tryck OK.
 * : Tryck Ctrl + S för att spara
 * : För mer information om konfigurationen se [Liferay and Eclipse Integration](http://oppna-program.googlecode.com/files/How%2Bto%2Bdebug%2BLiferay%2Bserver%2Bwith%2BEclipse.pdf).
 * Använda regionportalens tema
 * Installera PostgreSQL och koppla den till Liferay
 * : Börja med att ladda ner [PostgreSQL](http://www.postgresql.org/download/windows) och installera den. Du kommer att behöva ange lösenord till superanvändaren `postgres` samt ange installationsdirectory.
 * : Starta pgAdmin applikationen.
 * : Anslut till databasen genom att klicka på PostgreSQL ikonen i Server vyn. ![](http://oppna-program.googlecode.com/svn/wiki/bilder/RA/postgres/postgres_pgadmin.jpg "")
 * : Du får en varning som du kan ignorera (om du sparar ditt password).
 * : Skapa rollen `liferay` med specificerat password (se bild nedan).
 * : ![](http://oppna-program.googlecode.com/svn/wiki/bilder/RA/postgres/skapa_roll.jpg "")
 * : Ge rollen rättigheter (inherit rights from parent roles, can create database objects, can create roles). ![](http://oppna-program.googlecode.com/svn/wiki/bilder/RA/postgres/skapa_roll2.jpg "")
 * : Skapa en databas med namnet `lportal` definera databas settings enligt bild nedan. ![](http://oppna-program.googlecode.com/svn/wiki/bilder/RA/postgres/skapa_db.jpg "")
 * : Tryck ok
 * : Databasen `lportal` visas nu i rött i kolumnen till vänster. Anslut till database genom att klicka på den röda ikonen för databasen .
 * : Navigera till LIFERAY_HOME (T.ex `C:Programliferay-portal-6.0.6`) och skapa upp `portal-ext.properties` med följande innehåll. ![](http://oppna-program.googlecode.com/svn/wiki/bilder/RA/postgres/portal-ext-properties.jpg "")
 * : Verifiering: Starta nu liferay via Eclipse. ![](http://oppna-program.googlecode.com/svn/wiki/bilder/RA/postgres/starta_liferay.jpg "")
 * : Om fel kastas under starten - testa att starta om Liferay via Eclipse. Om det inte går att starta liferay utan fel i loggen så prova att göra connect till `liferay`databasen via command interfacet (SQL Shell).
 * : Om allt gått bra så skall det nu ha skapats ett antal nya tabeller i `lportal` databasen (se bild). http://oppna-program.googlecode.com/svn/wiki/bilder/RA/postgres/liferay_db.JPG
 * Konfigurera upp datasource via JNDI


# Introduktion 
Här beskrivs hur man sätter upp en portletanpassad utvecklingmiljö för Referens Arkitekturen (RA).

## Referenser 
 * [Anvisningar_Utvecklingsmiljo]
 * [Liferay and Eclipse Integration](http://oppna-program.googlecode.com/files/How%2Bto%2Bdebug%2BLiferay%2Bserver%2Bwith%2BEclipse.pdf) (Liferay 5.2.3)

# Förutsättningar 
Det förutsätts att man har följt [Anvisningar_Utvecklingsmiljo] innan portletanpassningarna appliceras.

# Installation och konfiguration av Liferay i Eclipse 
 #: Börja med att ladda ner [Liferay](http://sourceforge.net/projects/lportal/files/Liferay%20Portal/liferay-portal-tomcat-6.0-5.2.3.zip) och packa upp under exempelvis c:\Program
 #: Öppna ditt portletprojekt i Eclipse.
 #: Välj File -> New -> Other...
 #: Välj Server -> Server och tryck Next
 #: Välj Apache -> Tomcat v6.0 Server
 #: Fyll i Server name: 'Liferay v6.0.6 on Tomcat v6.0 Server at localhost' och tryck Next. ![](http://oppna-program.googlecode.com/svn/wiki/bilder/RA/Anvisningar_Utvecklingsmiljo_define_liferay_server_steg1.jpg "")
 #: Tryck Browse och välj LIFERAY_HOME\tomcat-6.0.18 (T.ex C:\Program\liferay-portal-6.0.6\tomcat-6.0.29). Tryck Add...  ![](http://oppna-program.googlecode.com/svn/wiki/bilder/RA/Anvisningar_Utvecklingsmiljo_define_liferay_server_steg2.jpg "")
 #: Tryck Finish
 #: Det kommer nu att dyka upp en server i server-vyn. Dubbelklicka på den för att öppna server-konfigurationen.
 #: Under Server Locations välj ’Use Tomcat installation’
 #: Under Server Locations -> Deploy path ändra till webapps
 #: Under Timeouts -> Start (in seconds) ändra till 900  ![](http://oppna-program.googlecode.com/svn/wiki/bilder/RA/Anvisningar_Utvecklingsmiljo_define_liferay_server_steg3.jpg "")
 #: Tryck Ctrl + S för att spara
 #: Starta den definierade servern i Eclipse, detta för att en Run configuration skall skapas
 #: Stoppa servern 
 #: Under General Information välj 'Open launch configuration'
 #: Under Arguments -> VM Arguments 
 #: Säkerställ att följande argument finns definierade (modifiera sökvägarna efter installation): -Dfile.encoding#UTF8 -Dorg.apache.catalina.loader.WebappClassLoader.ENABLE_CLEAR_REFERENCES#false -Djava.util.logging.manager#org.apache.juli.ClassLoaderLogManager -Djava.security.auth.login.config#"C:\Program Files\liferay-portal-6.0.6\tomcat-6.0.29\conf\jaas.config" -Djava.util.logging.config.file#"C:\Program Files\liferay-portal-6.0.6\tomcat-6.0.29\conf\logging.properties" -Djava.io.tmpdir#"C:\Program Files\liferay-portal-6.0.6\tomcat-6.0.29\temp" -Dexternal-properties#"C:\Program Files\liferay-portal-6.0.6\portal-ide.properties" -Dcatalina.base#"C:\Program Files\liferay-portal-6.0.6\tomcat-6.0.29" -Dcatalina.home#"C:\Program Files\liferay-portal-6.0.6\tomcat-6.0.29" -Dwtp.deploy#"C:\Program Files\liferay-portal-6.0.6\tomcat-6.0.29\webapps" -Djava.endorsed.dirs#"C:\Program Files\liferay-portal-6.0.6\tomcat-6.0.29\endorsed" -Xmx1024m -XX:MaxPermSize#256m -Duser.timezone#Europe/Stockholm -XX:+UseConcMarkSweepGC -XX:+CMSClassUnloadingEnabled
 #: Tryck OK.
 #: Tryck Ctrl + S för att spara
 #: För mer information om konfigurationen se [Liferay and Eclipse Integration](http://oppna-program.googlecode.com/files/How%2Bto%2Bdebug%2BLiferay%2Bserver%2Bwith%2BEclipse.pdf).

# Använda regionportalens tema 
Se [beskrivning](http://code.google.com/p/oppna-program-portalramverk/wiki/RegionportalensTemaByggDriftsattning) av hur regionportalens tema används under utveckling.

# Installera PostgreSQL och koppla den till Liferay 
 #: Börja med att ladda ner [PostgreSQL](http://www.postgresql.org/download/windows) och installera den. Du kommer att behöva ange lösenord till superanvändaren `postgres` samt ange installationsdirectory.
 #: Starta pgAdmin applikationen.
 #: Anslut till databasen genom att klicka på PostgreSQL ikonen i Server vyn. ![](http://oppna-program.googlecode.com/svn/wiki/bilder/RA/postgres/postgres_pgadmin.jpg "")
 #: Du får en varning som du kan ignorera (om du sparar ditt password).
 #: Skapa rollen `liferay` med specificerat password (se bild nedan).
 #: ![](http://oppna-program.googlecode.com/svn/wiki/bilder/RA/postgres/skapa_roll.jpg "")
 #: Ge rollen rättigheter (inherit rights from parent roles, can create database objects, can create roles). ![](http://oppna-program.googlecode.com/svn/wiki/bilder/RA/postgres/skapa_roll2.jpg "")
 #: Skapa en databas med namnet `lportal` definera databas settings enligt bild nedan. ![](http://oppna-program.googlecode.com/svn/wiki/bilder/RA/postgres/skapa_db.jpg "")
 #: Tryck ok
 #: Databasen `lportal` visas nu i rött i kolumnen till vänster. Anslut till database genom att klicka på den röda ikonen för databasen .
 #: Navigera till LIFERAY_HOME\ (T.ex `C:\Program\liferay-portal-6.0.6`) och skapa upp `portal-ext.properties` med följande innehåll. ![](http://oppna-program.googlecode.com/svn/wiki/bilder/RA/postgres/portal-ext-properties.jpg "")
 #: Verifiering: Starta nu liferay via Eclipse. ![](http://oppna-program.googlecode.com/svn/wiki/bilder/RA/postgres/starta_liferay.jpg "")
 #: Om fel kastas under starten - testa att starta om Liferay via Eclipse. Om det inte går att starta liferay utan fel i loggen så prova att göra connect till `liferay`databasen via command interfacet (SQL Shell).
 #: Om allt gått bra så skall det nu ha skapats ett antal nya tabeller i `lportal` databasen (se bild). http://oppna-program.googlecode.com/svn/wiki/bilder/RA/postgres/liferay_db.JPG

# Konfigurera upp datasource via JNDI 
Detta görs för att utnyttja gemensam databas pooling för alla portlets. [http://code.google.com/p/oppna-program/wiki/Anvisningar_JNDI_LiferayTomcat]
