
# Databas konfiguration med JNDI i Liferay-Tomcat 

# Inledning 
*OBS:* Nedanst�ende beskrivning �r endast till�mplig om man har portlets som beh�ver en databaskoppling. Annars kan man hoppa �ver denna beskrivning.

Liferay anv�nder sig av tv� poolade kopplingar till databasen. Dessa konfigureras i portal-ext.properties och skapas internt vid uppstart av servern.

Den f�rsta poolen anv�nds f�r snabba fr�gor, (enbart counter servicen, som h�mtar id n�r ett nya objekt skall skapas), medan den andra anv�nds f�r allting annat.

Denna uppdelning g�rs f�r att en l�ngsam l�sning inte skall stoppa upp en snabb skrivning. Man har �ven m�jlighet att konfigurera dessa pooler olika f�r att trimma installationen efter hur den anv�nds.

Portlets som skapats med Liferays servicebuilder kommer automatiskt att kopplas mot dessa pooler, s� d� fungerar detta direkt. Men om portleten tagits fram frist�ende fr�n Liferay s� beh�ver milj�n konfigureras s� att �ven dessa kan anv�nda en gemensam poolad koppling till databasen.

I RegionPortalen har vi valt att l�gga in en gemensam databas pool f�r egna portlet separerad fr�n Liferays pooler f�r att p� ett tydligt s�tt kunna separera ansvar och konfiguration.


# Upps�ttning av databas pool f�r Portlets 

Steg 1 - 3 utf�rs av Portal administrat�ren.

Steg 4 - 5 utf�rs av Portlet utvecklaren.

*OBS:* Om du s�tter upp detta lokalt f�r utveckling och anv�nder *eclipse* s� kan det vara n�dv�ndigt att 'server.xml' och 'context.xml' som omn�mns nedan m�ste vara de som finns under den lokala 'workspace' foldern/Servers/'eclipse namn p� servern'. Om du f�r problem med att du inte kan starta servern p.g.a. out-of-synch s� �ppna Project Explorer och markera servern d�r och g�r refresh.

*1. G�r pool hanteraren (c3p0) tillg�nglig f�r Tomcat*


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
    

OBS! Fyll i v�rden f�r ' username, password, host, port, database '

*3. Tillg�ngligg�r denna resurs f�r portlets*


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
     
eller i n�gon fil som l�ses upp under Springs context initialisering.

    ...
    <bean id="dataSource"
          class="org.springframework.jndi.JndiObjectFactoryBean">
        <property name#"jndiName" value"java:comp/env/jdbc/PortalDbPool" />
    </bean>
    ...
    

----

 [ Tomcat ]  ( Tomcat ) (i)(pool)(databas)(Liferay�s)(av)(Konfiguration)(JNDI_Liferay)
