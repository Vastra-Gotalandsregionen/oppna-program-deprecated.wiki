




# Inneh�ll  


* Inneh�ll 
* Introduktion 
* Implementation av webservices 
 * Ramverk 
 * Exempel 
  * schema 
  * intsvc 
* Konsumtion av webservices 
 * Ramverk 
 * Exempel 

# Introduktion 

H�r beskrivs hur man implementerar integrationstj�nster och komponenttj�nster i form av webservices i Java enligt de mer generella riktlinjer som �terfinns i  [ Anvisningar_WSDL_design ]  ( Anvisningar_WSDL_design )  och  [ Anvisningar_Versionering_XMLSchema ]  ( Anvisningar_Versionering_XMLSchema ) .

F�r integrationstj�nster g�ller att XML-scheman k�llkodsm�ssigt skall placeras i projektet _schema_ och sj�lva webservice-implementationen inkl wsdl-fil etc placeras i _intsvc_ - se  [ Anvisningar_Kallkodstruktur ]  ( Anvisningar_Kallkodstruktur )  f�r ytterligare information. 

TODO: I dagsl�get �r det inte utrett var ev extra k�llkod f�r komponenttj�nster skall ligga (ut�ver implementationen under _svc_), se  [ RA_Todo ]  ( RA_Todo ) . Nuvarande f�rslag �r att, i de fall en komponenttj�nst skall exponeras som en webservice (t ex f�r att g�ras tillg�nglig fr�n en portlet, en annan verksamhetskomponent eller en rik klient) skapa ett nytt projekt under modules d�r wsdl-fil, XML schema, (ev) k�llkod och Apache CXF-konfiguration f�r ligga. Not: Till skillnad fr�n integrationstj�nsterna s� �gs en komponenttj�nsts wsdl-fil och XML schema lokalt, inte av PTI. 

# Implementation av webservices  

## Ramverk 

F�r att implementera webservices i Java anv�nds ramverket [Apache CXF](http://cxf.apache.org/ ). 

## Exempel  

I referensapplikationen _addressbook_ finns ett exempel p� en implementation av en integrationstj�nst mha Apache CXF. De projekt som �r av intresse �r fr�mst _schema_ och _intsvc_. 

### schema 

WSDL-fil och XML scheman f�r webservicen finns under `src/main/wsdl` i schema-projektet (i ett verkligt scenario har de kopierats hit fr�n ett centralt repository som �gs av PTI). 

I maven-filen `pom.xml` finns exempel p� hur man genererar upp bindningsfiler fr�n ovanst�ende WSDL och XML Schema mha jax-ws.

### intsvc  
Sj�lva implementationen av webservicen �terfinns under `intsvc`. I `web.xml` under WEB-INF finns Apache CXFs servlet konfigurerad: 

    <servlet>
    	<servlet-name>CXFServlet</servlet-name>
    	<servlet-class>
    		org.apache.cxf.transport.servlet.CXFServlet
    	</servlet-class>
    	<load-on-startup>1</load-on-startup>
    </servlet>
    
    <servlet-mapping>
    	<servlet-name>CXFServlet</servlet-name>
    	<url-pattern>/*</url-pattern>
    </servlet-mapping>
    

Apache CXF �r integrerat i Spring och konfigureras mha Spring. Filen spring-cxf-config.xml (ocks� under WEB-INF) inneh�ller konfiguration av webbservicen _!AddressService_: 

    <jaxws:endpoint id="Address.AddressEntryIntServiceSEI"
        implementor="#Address.AddressEntryIntService"
        address="/AddressServiceV1" />
    


I denna konfiguration har vi angett att tj�nsten implementeras av `#Address.AddressEntryIntService`. Konfiguration av denna service finns i den vanliga `service-config.xml`-filen under `src/main/resources`: 

    <bean id="Address.AddressEntryIntService"   
         class="se.vgr.javg.refsystems.addressbook.address.intsvc.AddressEntryIntServiceImpl">
    	<property name="addressService"
    	    ref="Address.AddressService" />
    </bean>
    
    

Denna konfiguration injektar en `Address.AddressService` fr�n `svc`-projektet i `Address.AddressEntryIntService`. Denna anv�nds i implementationen av webservicen.

# Konsumtion av webservices  

## Ramverk 

Precis som vid exponering av webservices anv�nds ramverket [Apache CXF](http://cxf.apache.org/ ) f�r konsumtion av webservices i Java. 

## Exempel  

I referenssystemet `addressbook` finns en verksamhetskomponent `address-wsclient` som visar hur man konsumerar en webservice. 

Kompositen `main` inneh�ller en stand-alone Javaapplikation (packas ihop som en k�rbar jar-fil i applikationen `address-wsclient`) som har som enda syfte att anropa en webservice. Detta g�rs i klassen `se.vgr.javg.refsystems.addressbook.addresswsclient.AddressBookIntSvcClient`. Webservicen injektas mha Spring, se `services-config.xml` under `src/main/resources` f�r detaljer. Notera att adressen till webservicen anges som en del av Spring-konfigurationen. 

I exemplet bootstrappas Spring manuellt i klassens main-metod, detta �r endast f�r att h�lla exemplet s� litet som m�jligt. Ett mer typiskt anv�ndande vore i en webbapplikation d�r Spring's !ContextLoaderListener skulle ha konfigurerats p� vanligt vis, i `web.xml`.

 
