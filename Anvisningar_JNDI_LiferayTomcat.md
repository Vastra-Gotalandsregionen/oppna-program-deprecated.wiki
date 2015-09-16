
# Databas konfiguration med JNDI i Liferay-Tomcat 

# Inledning 
*OBS:* Nedanstående beskrivning är endast tillämplig om man har portlets som behöver en databaskoppling. Annars kan man hoppa över denna beskrivning.

Liferay använder sig av två poolade kopplingar till databasen. Dessa konfigureras i portal-ext.properties och skapas internt vid uppstart av servern.

Den första poolen används för snabba frågor, (enbart counter servicen, som hämtar id när ett nya objekt skall skapas), medan den andra används för allting annat.

Denna uppdelning görs för att en långsam läsning inte skall stoppa upp en snabb skrivning. Man har även möjlighet att konfigurera dessa pooler olika för att trimma installationen efter hur den används.

Portlets som skapats med Liferays servicebuilder kommer automatiskt att kopplas mot dessa pooler, så då fungerar detta direkt. Men om portleten tagits fram fristående från Liferay så behöver miljön konfigureras så att även dessa kan använda en gemensam poolad koppling till databasen.

I RegionPortalen har vi valt att lägga in en gemensam databas pool för egna portlet separerad från Liferays pooler för att på ett tydligt sätt kunna separera ansvar och konfiguration.


# Uppsättning av databas pool för Portlets 

Steg 1 - 3 utförs av Portal administratören.

Steg 4 - 5 utförs av Portlet utvecklaren.

*OBS:* Om du sätter upp detta lokalt för utveckling och använder *eclipse* så kan det vara nödvändigt att 'server.xml' och 'context.xml' som omnämns nedan måste vara de som finns under den lokala 'workspace' foldern/Servers/'eclipse namn på servern'. Om du får problem med att du inte kan starta servern p.g.a. out-of-synch så öppna Project Explorer och markera servern där och gör refresh.

*1. Gör pool hanteraren (c3p0) tillgänglig för Tomcat*


    cp <TOMCAT_HOME>/webapps/ROOT/WEB-INF/lib/c3p0.jar <TOMCAT_HOME>/lib/ext/
    

*2. Skapa en global JNDI resurs i Tomcat*


    <TOMCAT_HOME>/conf/server.xml
    

    <GlobalNamingResources>
        ...
        <Resource name="jdbc/PortalDbPool"
                  auth="Container"
                  description="VGR DB Connection"
                  maxPoolSize="20"
                  minPoolSize="5"
                  acquireIncrement="1"
                  testConnectionOnCheckin="true"
                  idleConnectionTestPeriod="60"
                  user="<username>"
                  password="<password>"
                  factory="org.apache.naming.factory.BeanFactory"
                  type="com.mchange.v2.c3p0.ComboPooledDataSource"
                  jdbcUrl="jdbc:postgresql://<host>:<port>/<database>"
        />
    </GlobalNamingResources>
    

OBS! Fyll i värden för ' username, password, host, port, database '

*3. Tillgängliggör denna resurs för portlets*


    <TOMCAT_HOME>/conf/context.xml
    

    <ResourceLink name="jdbc/PortalDbPool"
                  type="javax.sql.DataSource"
                  global="jdbc/PortalDbPool" />
    

*4. Editera din portlets web.xml*


    .../webapps/WEB-INF/web.xml
    

    <web-app ...>
        <display-name>...</display-name>
        <description>...</description>
    
        <resource-ref>
            <description>LiferayPool Datasource</description>
            <res-ref-name>jdbc/PortalDbPool</res-ref-name>
            <res-type>javax.sql.DataSource</res-type>
            <res-auth>Container</res-auth>
        </resource-ref>
        ...
    </web-app>
    

*5. Din portlets Spring konfiguration*


    .../resources/local-jpa-infrastructure-configuration.xml
     
eller i någon fil som läses upp under Springs context initialisering.

    ...
    <bean id="dataSource"
          class="org.springframework.jndi.JndiObjectFactoryBean">
        <property name#"jndiName" value"java:comp/env/jdbc/PortalDbPool" />
    </bean>
    ...
    

----

 [ Tomcat ]  ( Tomcat ) (i)(pool)(databas)(Liferay’s)(av)(Konfiguration)(JNDI_Liferay)
