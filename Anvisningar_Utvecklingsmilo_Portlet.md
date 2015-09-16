




# Innehåll 


* Innehåll 
* Introduktion 
 * Referenser 
* Förutsättningar 
* Installation och konfiguration av Liferay i Eclipse 
*UTF8 -Dorg.apache.catalina.loader.WebappClassLoader.ENABLE_CLEAR_REFERENCES
*org.apache.juli.ClassLoaderLogManager -Djava.security.auth.login.config
*"C:\Program Files\liferay-portal-6.0.6\tomcat-6.0.29\conf\logging.properties" -Djava.io.tmpdir
*"C:\Program Files\liferay-portal-6.0.6\portal-ide.properties" -Dcatalina.base
*"C:\Program Files\liferay-portal-6.0.6\tomcat-6.0.29" -Dwtp.deploy
*"C:\Program Files\liferay-portal-6.0.6\tomcat-6.0.29\endorsed" -Xmx1024m -XX:MaxPermSize
* Använda regionportalens tema 
* Installera PostgreSQL och koppla den till Liferay 
* Konfigurera upp datasource via JNDI 

# Introduktion 
Här beskrivs hur man sätter upp en portletanpassad utvecklingmiljö för Referens Arkitekturen (RA).

## Referenser 
 *  [ Anvisningar_Utvecklingsmiljo ]  ( Anvisningar_Utvecklingsmiljo ) 
 * [Liferay and Eclipse Integration](https://github.com/Vastra-Gotalandsregionen/oppna-program//files/How%2Bto%2Bdebug%2BLiferay%2Bserver%2Bwith%2BEclipse.pdf ) (Liferay 5.2.3)

# Förutsättningar 
Det förutsätts att man har följt  [ Anvisningar_Utvecklingsmiljo ]  ( Anvisningar_Utvecklingsmiljo )  innan portletanpassningarna appliceras.

# Installation och konfiguration av Liferay i Eclipse 
 1. : Börja med att ladda ner [Liferay](http://sourceforge.net/projects/lportal/files/Liferay%20Portal/liferay-portal-tomcat-6.0-5.2.3.zip ) och packa upp under exempelvis c:\Program
 1. : Öppna ditt portletprojekt i Eclipse.
 1. : Välj File -> New -> Other...
 1. : Välj Server -> Server och tryck Next
 1. : Välj Apache -> Tomcat v6.0 Server
 1. : Fyll i Server name: 'Liferay v6.0.6 on Tomcat v6.0 Server at localhost' och tryck Next. https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Utvecklingsmiljo_define_liferay_server_steg1.jpg
 1. : Tryck Browse och välj LIFERAY_HOME\tomcat-6.0.18 (T.ex C:\Program\liferay-portal-6.0.6\tomcat-6.0.29). Tryck Add...  https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Utvecklingsmiljo_define_liferay_server_steg2.jpg
 1. : Tryck Finish
 1. : Det kommer nu att dyka upp en server i server-vyn. Dubbelklicka på den för att öppna server-konfigurationen.
 1. : Under Server Locations välj ’Use Tomcat installation’
 1. : Under Server Locations -> Deploy path ändra till webapps
 1. : Under Timeouts -> Start (in seconds) ändra till 900  https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_Utvecklingsmiljo_define_liferay_server_steg3.jpg
 1. : Tryck Ctrl + S för att spara
 1. : Starta den definierade servern i Eclipse, detta för att en Run configuration skall skapas
 1. : Stoppa servern 
 1. : Under General Information välj 'Open launch configuration'
 1. : Under Arguments -> VM Arguments 
 1. : Säkerställ att följande argument finns definierade (modifiera sökvägarna efter installation): -Dfile.encoding#UTF8 -Dorg.apache.catalina.loader.WebappClassLoader.ENABLE_CLEAR_REFERENCESfalse -Djava.util.logging.manager#org.apache.juli.ClassLoaderLogManager -Djava.security.auth.login.config"C:\Program Files\liferay-portal-6.0.6\tomcat-6.0.29\conf\jaas.config" -Djava.util.logging.config.file#"C:\Program Files\liferay-portal-6.0.6\tomcat-6.0.29\conf\logging.properties" -Djava.io.tmpdir"C:\Program Files\liferay-portal-6.0.6\tomcat-6.0.29\temp" -Dexternal-properties#"C:\Program Files\liferay-portal-6.0.6\portal-ide.properties" -Dcatalina.base"C:\Program Files\liferay-portal-6.0.6\tomcat-6.0.29" -Dcatalina.home#"C:\Program Files\liferay-portal-6.0.6\tomcat-6.0.29" -Dwtp.deploy"C:\Program Files\liferay-portal-6.0.6\tomcat-6.0.29\webapps" -Djava.endorsed.dirs#"C:\Program Files\liferay-portal-6.0.6\tomcat-6.0.29\endorsed" -Xmx1024m -XX:MaxPermSize256m -Duser.timezone=Europe/Stockholm -XX:+UseConcMarkSweepGC -XX:+CMSClassUnloadingEnabled
 1. : Tryck OK.
 1. : Tryck Ctrl + S för att spara
 1. : För mer information om konfigurationen se [Liferay and Eclipse Integration](https://github.com/Vastra-Gotalandsregionen/oppna-program//files/How%2Bto%2Bdebug%2BLiferay%2Bserver%2Bwith%2BEclipse.pdf ).

# Använda regionportalens tema 
Se [beskrivning](https://github.com/Vastra-Gotalandsregionen/oppna-program-portalramverk/wiki/RegionportalensTemaByggDriftsattning ) av hur regionportalens tema används under utveckling.

# Installera PostgreSQL och koppla den till Liferay 
 1. : Börja med att ladda ner [PostgreSQL](http://www.postgresql.org/download/windows ) och installera den. Du kommer att behöva ange lösenord till superanvändaren `postgres` samt ange installationsdirectory.
 1. : Starta pgAdmin applikationen.
 1. : Anslut till databasen genom att klicka på PostgreSQL ikonen i Server vyn. https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/postgres/postgres_pgadmin.jpg
 1. : Du får en varning som du kan ignorera (om du sparar ditt password).
 1. : Skapa rollen `liferay` med specificerat password (se bild nedan).
 1. : https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/postgres/skapa_roll.jpg
 1. : Ge rollen rättigheter (inherit rights from parent roles, can create database objects, can create roles). https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/postgres/skapa_roll2.jpg
 1. : Skapa en databas med namnet `lportal` definera databas settings enligt bild nedan. https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/postgres/skapa_db.jpg
 1. : Tryck ok
 1. : Databasen `lportal` visas nu i rött i kolumnen till vänster. Anslut till database genom att klicka på den röda ikonen för databasen .
 1. : Navigera till LIFERAY_HOME\ (T.ex `C:\Program\liferay-portal-6.0.6`) och skapa upp `portal-ext.properties` med följande innehåll. https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/postgres/portal-ext-properties.jpg
 1. : Verifiering: Starta nu liferay via Eclipse. https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/postgres/starta_liferay.jpg
 1. : Om fel kastas under starten - testa att starta om Liferay via Eclipse. Om det inte går att starta liferay utan fel i loggen så prova att göra connect till `liferay`databasen via command interfacet (SQL Shell).
 1. : Om allt gått bra så skall det nu ha skapats ett antal nya tabeller i `lportal` databasen (se bild). https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/postgres/liferay_db.JPG

# Konfigurera upp datasource via JNDI 
Detta görs för att utnyttja gemensam databas pooling för alla portlets.  [ https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_JNDI_LiferayTomcat ]  ( https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_JNDI_LiferayTomcat ) 
