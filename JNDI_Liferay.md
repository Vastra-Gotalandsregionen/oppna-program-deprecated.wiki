
1. Konfiguration s� att Liferay anv�nder en JNDI resurs i Tomcat.

_-- OBS - enbart information, ej rekomenderat f�rfaringss�tt -- _

# Inledning 

Det g�r �ven att konfigurera Liferays databas pooler som en JNDI resurs i Tomcat. 

Detta kan g�ras p� tv� s�tt, antingen som en lokal resurs direkt i ROOT.xml eller som en global resurs i server.xml. S�tter man upp det som en global resurs s� kan frist�ende portlets anv�nda denna resurs.

Det �r det andra fallet med en global jndi resurs som beskrivs nedan.

# Steg f�r steg instruktion 

*1. Skapa en global JNDI resurs i Tomcat.*


    <TOMCAT_HOME>/conf/server.xml
    
    ...
    <GlobalNamingResources>
       <Resources name="jdbc/LiferayPool"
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
                  jdbcUrl="jdbc:postgresql://<host>:<port>/<database>" />
        ...
    </GlobalNamingResources>
    ...
    

*2. Tillg�ngligg�r resursen f�r Liferay*


    <TOMCAT_HOME>/conf/Catalina/localhost/ROOT.xml
    
    <Context path#"" crossContext"true">
        ...
        <ResourceLink name="jdbc/LiferayPool" 
                      type="javax.sql.DataSource"
                      global="jdbc/LiferayPool" />
    </Context>
    

*3. Configurera Liferay att anv�nda db-poolen*


    <LIFERAY_HOME>/portal-ext.properties
    
    1. 
    1.  Database setup
    1. 
    jdbc.default.jndi.name=jdbc/LiferayPool
    

----

N�r detta �r gjort �r det m�jligt att l�ta dina egna portlets koppla upp sig mot denna globala JNDI resurs ocks�. 

F�rfaringss�ttet �r precis samma som n�r man satt upp en separat global JNDI dbpool, fast h�r kopplar man mot JDNI namnet som Liferay anv�nder. 

*4. Tillg�ngligg�r resursen f�r dina portlets*


    <TOMCAT_HOME>/conf/context.xml
    
    <Context>
        ...
        <ResourceLink name="jdbc/LiferayPool" 
                      type="javax.sql.DataSource"
                      global="jdbc/LiferayPool" />
    </Context>
    

*5. Din portlets web.xml*


    .../webapps/WEB-INF/web.xml
    
    <web-app ...>
        <display-name>...</display-name>
        <description>...</description>
    
        <resource-ref>
            <description>LiferayPool Datasource</description>
            <res-ref-name>jdbc/LiferayPool</res-ref-name>
            <res-type>javax.sql.DataSource</res-type>
            <res-auth>Container</res-auth>
        </resource-ref>
        ...
    </web-app>
    

*6. Din portlets Spring configuration*


    .../resources/local-jpa-infrastructure-configuration.xml
    
    ...
    <bean id="dataSource"
          class="org.springframework.jndi.JndiObjectFactoryBean">
        <property name#"jndiName" value"java:comp/env/jdbc/LiferayPool" />
    </bean>
    ...
    
