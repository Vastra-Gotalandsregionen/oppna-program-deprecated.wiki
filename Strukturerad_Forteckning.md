



*Denna sida �r under arbete*

# Inneh�ll 


* Inneh�ll 
* Syfte 
* Undantag 
* Format / F�rklaring 
* Gruppering av mjukvara 
 * Konfigureringshantering 
 * Kontinuerlig integration 
 * Runtimemilj� 
 * Utvecklingsmilj� 
 * Ramverk f�r Kommunikation/webservices/rest/xml/RSS 
  * SOAP-baserad Web Service ([JAX-WS](http://jcp.org/en/jsr/summary?id=224 )) 
  * REST-baserad Web Service ([JAX-RS](http://jcp.org/en/jsr/summary?id=311 )) 
  * RSS / ATOM [ATOM (Syndicate Format)](http://www.ietf.org/rfc/rfc4287.txt ) [ATOM (Publishing Format)](http://www.ietf.org/rfc/rfc5023.txt )
  * XML-binding ([JAXB](http://jcp.org/en/jsr/detail?id=222 ))
  * JSon-binding 
  * HTTP-client 
 * Ramverk f�r Javautveckling 
  * Serverutveckling 
  * Javascript & Gr�nssnittsutveckling (se �ven [Riktlinjer f�r Javascript](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Riktlinjer_for_JavaScript ) samt [beslut RFC 37](https://github.com/Vastra-Gotalandsregionen//oppna-program/issues/detail?id=37 )) 
  * Ramverk f�r webbs�kerhet 
*52 RFC 52])|| jSoup || 1.6 >
 * Ramverk f�r Test 
 * �vriga Ramverk 
* TODO's 

# Syfte  

Syftet med denna f�rteckning �r att:

  * Hj�lpa projektmedlemmar att snabbt se vilka komponenter som ska anv�ndas.
  * Hj�lpa projektmedlemmar att hitta dokumentation runt olika komponenter.
  
# Undantag 
  * Om ett projekt av n�gon anledning �nskar ett undantag fr�n dessa regler. T.ex. vill anv�nda en programvara som inte �r med i nedanst�ende lista eller en programvara / teknik p� ett annat s�tt �n f�reskrivet s� �r det m�jligt att skicka in en [RFC (Request For Change)](https://github.com/Vastra-Gotalandsregionen//oppna-program/issues/list ) som d� behandlas av Governance Council enligt definierad [Governance process](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Governance ).

# Format / F�rklaring  

|| *Namn* || *Namnet p� komponenten* ||
|| Info || Kort info om komponenten||
|| Leverant�r || Komponentens leverant�r eller open source organsation. ||
|| Versioner || De versioner av komponenten som har testats inom ramen f�r RA. ||
|| Download || URL d�r komponenten kan laddas ned ifr�n. ||
|| Dokumentation || URL d�r man hittar dokumentation och anv�ndarguider. ||
|| Status || (B)Bevakning, (P)Pilotstatus, (BA)Begr�nsad anv�ndning,(S)Standard, (U)Under utfasning, (X)Utfasad.||


|| *Status* || *F�rklaring* ||
|| (B)Bevakning || Inget aktivt arbete men av intresse att h�lla under bevakning. Ingen garanti f�r att det kommer att upph�jas till status standard. || 
|| (P)Pilotstatus || Att beaktas som "experimental"/utprovning. Ett utpekat projekt provar tekniken/produkten begr�nsad omfattning. Ingen garanti f�r att det kommer att upph�jas till status standard. || 
|| (BA)Begr�nsad anv�ndning || F�r endast anv�ndas efter godk�nnande av Governance Council. || 
|| (S)Standard || Utpekad version av en viss mjukvara som �r godk�nd f�r anv�ndning. || 
|| (U)Under utfasning || Att betraktas som  "declining". Gammal version eller hela mjukvaran skall ers�ttas n�r l�mpligt tillf�lle ges. Ingen nyutveckling till�ts men kan fortsatt anv�ndas i f�rvaltning i begr�nsad omfattning. Skall under normala f�rh�llande vara utfasad senast 18 m�nader efter det att beslut om utfasning tagits. || 
|| (X) Utfasad || F�r inte l�ngre anv�ndas. || 

# Gruppering av mjukvara 

## Konfigureringshantering 
|| *Namn* || *Info* || *Leverant�r* || *Versioner* || *Download* || *Dokumentation* || *Status* ||
|| Subclipse || Alternativ eclipseplugin f�r subversion || Tigris.org ||  || http://subclipse.tigris.org/ || http://subclipse.tigris.org/ || S ||
|| Subversion || Versionshanteringssystem - finns ett antal olika klienter - se nedan. || Tigris.org || 1.6.x || http://subversion.tigris.org/getting.html (se �ven dokumentet [  Anvisningar_Verktyg_Subversion.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/Generellt/Konfigurationshantering/Anvisningar_Verktyg_Subversion.doc ) f�r olika klienter) || http://subversion.tigris.org samt dokumentet [  Anvisningar_Verktyg_Subversion.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/Generellt/Konfigurationshantering/Anvisningar_Verktyg_Subversion.doc ). || S ||
|| Subversive || Eclipseplugin f�r subversion || Eclipse ||  || http://www.eclipse.org/subversive/ || http://www.eclipse.org/subversive/ samt dokumentet [  Anvisningar_Verktyg_Subversion.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/Generellt/Konfigurationshantering/Anvisningar_Verktyg_Subversion.doc ). || S ||

## Kontinuerlig integration 
|| *Namn* || *Info* || *Leverant�r* || *Versioner* || *Download* || *Dokumentation* || *Status* ||
|| Jenkins || CI-verktyg som anv�nds f�r att bygga javaprojekt kontinuerligt || jenkins-ci || >1.395 || http://mirrors.jenkins-ci.org/war/latest/jenkins.war || http://wiki.jenkins-ci.org/display/JENKINS/Use+Jenkins || S ||

## Runtimemilj� 
|| *Namn* || *Info* || *Leverant�r* || *Versioner* || *Download* || *Dokumentation* || *Status* ||
|| !WebSphere Application Server || Applikationsserver || IBM || 6.1 ||  || http://www-01.ibm.com/software/webservers/appserv/was/ || U ||
|| !WebSphere Portal Server || Portalserver || IBM || 6.1 ||  || http://www-01.ibm.com/software/websphere/portal/ || U ||
|| Apache Tomcat || Applikationsserver || Apache || 6.0.x ||  || http://tomcat.apache.org/download-60.cgi || S ||
|| Liferay Portal Server || Portalserver || Liferay || 5.2 CE ||  || http://www.liferay.com/ || U ||
|| Liferay Portal Server || Portalserver || Liferay || 6 EE ||  || http://www.liferay.com/ || S ||

## Utvecklingsmilj� 
|| *Namn* || *Info* || *Leverant�r* || *Versioner* || *Download* || *Dokumentation* || *Status* ||
|| Maven || Byggverktyg || Apache || 3.0.4 || http://maven.apache.org || http://maven.apache.org samt  [ Anvisningar_Utvecklingsmiljo ]  ( Anvisningar_Utvecklingsmiljo )  || S ||
|| Maven || Byggverktyg || Apache || 2.2.1 || http://maven.apache.org || http://maven.apache.org samt  [ Anvisningar_Utvecklingsmiljo ]  ( Anvisningar_Utvecklingsmiljo )  || U ||
|| Eclipse || IDE || Eclipse || 3.6.x (Helios) || http://www.eclipse.org/downloads || Se http://www.eclipse.org,  [s�tta upp systemet i Eclipse](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Utvecklingsmiljo#S�tta_upp_systemet_i_Eclipse ) samt [anpassningar av Eclipse](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anpassningar_av_VGRs_utvecklingsmiljo ) f�r hur man konfigurerar Eclipse och installerar standard pluginer. || S ||
|| Tomcat || Applikationsserver f�r utveckling/test || Apache || 6.0.x || http://tomcat.apache.org/ || http://tomcat.apache.org/ samt  [ Anvisningar_Utvecklingsmiljo ]  ( Anvisningar_Utvecklingsmiljo )  och [Anvisningar_Anslutningsskikt_Webb.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/JavaEE/Anvisningar_Anslutningsskikt_Webb.doc ). || S ||
|| Liferay Portal Server || Portalserver || Liferay || 5.2 CE || http://www.liferay.com || || U ||
|| Liferay Portal Server || Portalserver (JSR 268) f�r utveckling/test. K�rs p� Tomcat (det finns en distribution d�r man laddar hem b�da tv� bundlade). || Liferay || 6 EE || [Liferay 6 download](http://sourceforge.net/projects/lportal/files/Liferay%20Portal/6.0.5/liferay-portal-tomcat-6.0.5.zip/download ) ||  [ Anvisningar_Utvecklingsmiljo ]  ( Anvisningar_Utvecklingsmiljo )  och [Anvisningar_Anslutningsskikt_Portlet.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/JavaEE/Anvisningar_Anslutningsskikt_Portlet.doc ). || S ||

## Ramverk f�r Kommunikation/webservices/rest/xml/RSS 
### SOAP-baserad Web Service ([JAX-WS](http://jcp.org/en/jsr/summary?id=224 )) 
|| *Namn* || *Info* || *Leverant�r* || *Versioner* || *Download* || *Dokumentation* || *Status* ||
|| Apache CXF || �ppen k�llkods ramverk f�r service ramverk baserat p� t.ex. JAX-WS || Apache || 2.4.x || Nedladdas mha maven || http://cxf.apache.org/ || P ||
|| Apache CXF || �ppen k�llkods ramverk f�r service ramverk baserat p� t.ex. JAX-WS || Apache || 2.3.x || Nedladdas mha maven || http://cxf.apache.org/ || S ||
|| Apache CXF || �ppen k�llkods ramverk f�r service ramverk baserat p� t.ex. JAX-WS || Apache || < 2.3 || Nedladdas mha maven || http://cxf.apache.org/ || U ||

### REST-baserad Web Service ([JAX-RS](http://jcp.org/en/jsr/summary?id=311 )) 
|| *Namn* || *Info* || *Leverant�r* || *Versioner* || *Download* || *Dokumentation* || *Status* ||
|| Apache CXF || �ppen k�llkods ramverk f�r service ramverk baserat p� t.ex. JAX-RS || Apache || 2.4.x || Nedladdas mha maven || http://cxf.apache.org/ || P ||
|| Apache CXF || �ppen k�llkods ramverk f�r service ramverk baserat p� t.ex. JAX-RS || Apache || 2.3.x || Nedladdas mha maven || http://cxf.apache.org/ || S ||
|| Apache CXF || �ppen k�llkods ramverk f�r service ramverk baserat p� t.ex. JAX-RS || Apache || < 2.3 || Nedladdas mha maven || http://cxf.apache.org/ || U ||

### RSS / ATOM [ATOM (Syndicate Format)](http://www.ietf.org/rfc/rfc4287.txt ) [ATOM (Publishing Format)](http://www.ietf.org/rfc/rfc5023.txt )
|| *Namn* || *Info* || *Leverant�r* || *Versioner* || *Download* || *Dokumentation* || *Status* ||
|| Apache Abdera || �ppen k�llkods ramverk f�r RSS / Atom klienter || Apache || 1.1.x || Nedladdas mha maven || http://abdera.apache.org/ || S ||

### XML-binding ([JAXB](http://jcp.org/en/jsr/detail?id=222 ))
|| *Namn* || *Info* || *Leverant�r* || *Versioner* || *Download* || *Dokumentation* || *Status* ||
|| JAXB || Ramverk f�r XML-binding || Oracle || 2.1.x || Nedladdas mha maven || http://jaxb.java.net/ || S ||
|| StAX || Ramverk f�r str�mande XML-binding || Oracle || - || Nedladdas mha maven || http://jcp.org/en/jsr/detail?id=173 || S ||
|| SAX || Ramverk f�r str�mande XML-binding || Oracle || - || Nedladdas mha maven || - || S ||
|| XStream || Ramverk f�r XML-binding, motsvarar Jaxb|| Thoughtworks || alla version || Nedladdas mha maven || http://xstream.codehaus.org/ || U ||

### JSon-binding 
|| *Namn* || *Info* || *Leverant�r* || *Versioner* || *Download* || *Dokumentation* || *Status* ||
|| Jackson || Ramverk f�r JSon-binding || - || 1.8.0 || http://wiki.fasterxml.com/JacksonDownload || http://jackson.codehaus.org/ || S ||
|| Jackson || Ramverk f�r JSon-binding || - || < 1.8.0 || http://wiki.fasterxml.com/JacksonDownload || http://jackson.codehaus.org/ || U ||

### HTTP-client 
|| *Namn* || *Info* || *Leverant�r* || *Versioner* || *Download* || *Dokumentation* || *Status* ||
|| Apache HttpComponents || HTTP anrop || Apache || 4.0.x || http://wiki.fasterxml.com/JacksonDownload || Enligt http://hc.apache.org/httpclient-3.x/ �r "Commons HttpClient" projektet end of life och ersatt med [Apache HttpComponents](http://hc.apache.org/ ) projektet.<br> || S ||


## Ramverk f�r Javautveckling 
|| *Namn* || *Info* || *Leverant�r* || *Versioner* || *Download* || *Dokumentation* || *Status* ||
|| Spring Framework || Ramverk f�r l�s koppling av komponenter/klasser genom dependency injection. || !SpringSource || 3.0.x || Nedladdas mha maven || http://www.springsource.org/ samt  [ Anvisningar_Verksamhetsskikt ]  ( Anvisningar_Verksamhetsskikt )  || S ||
|| Spring Framework || Ramverk f�r l�s koppling av komponenter/klasser genom dependency injection. || !SpringSource || <= 2.5.6 || Nedladdas mha maven || http://www.springsource.org/ samt  [ Anvisningar_Verksamhetsskikt ]  ( Anvisningar_Verksamhetsskikt )  || U ||
|| Spring Ldap || Webbramverket Spring Ldap anv�nds f�r underl�tta �tkomst mot Ldap-kataloger. || !SpringSource || 1.3.0 || Nedladdas mha maven||  || S ||
|| JPA || Java Persitence API - Anv�nds f�r kommunikation med db || Nedladdas mha maven || 2.0.x  ||  || http://en.wikipedia.org/wiki/Java_Persistence_API || S ||
|| Hibernate || Implementation av JPA || JBoss || 3.4.x || http://www.hibernate.org/ || http://www.hibernate.org/ || S ||


### Serverutveckling 
|| *Namn* || *Info* || *Leverant�r* || *Versioner* || *Download* || *Dokumentation* || *Status* ||
|| Facelets || En renderingsteknik f�r JSF som bygger p� XHTML-templates. || java.net || 1.1.14 || Nedladdas mha maven || https://facelets.dev.java.net/ samt [Anvisningar_Anslutningsskikt_Webb.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/JavaEE/Anvisningar_Anslutningsskikt_Webb.doc ) || BA ||
|| JSF || Java Server Faces, Standard/ramverk f�r webbutveckling (MVC) inom Java EE. || Sun || 1.2 || Nedladdas mha maven Suns RI �r den implemenetation som anv�nds. || http://www.jcp.org/en/jsr/detail?id=127 samt [Anvisningar_Anslutningsskikt_Webb.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/JavaEE/Anvisningar_Anslutningsskikt_Webb.doc ) || BA ||
|| JSP  || Java Server Pages, vynderings teknologi || Oracle || 2.0 || - || [JSP technology](http://www.oracle.com/technetwork/java/javaee/jsp/index.html ) || S ||
|| Portlet-Api || Anv�nds f�r utveckling av portlets. (JSR-268) || Nedladdas mha maven || 2.0 ||  || [Spring Dokumentation](http://www.springsource.org/spring-framework#documentation ) <br> http://jcp.org/en/jsr/detail?id=268 <br> Anvisningar_Utvecklingsmilo_Portlet  || S ||
|| Spring MVC || Model View Controller ramverk f�r webbutveckling || SpringSource || 3.0.x || - || [Spring Dokumentation](http://www.springsource.org/spring-framework#documentation ) || S ||
|| Spring portlet MVC || Model View Controller ramverk f�r portlet utveckling|| SpringSource || 3.0.x || - || [Spring Dokumentation](http://www.springsource.org/spring-framework#documentation ) || S ||
|| Spring Webflow (SWF) || Webbramverket Spring Webflow anv�nds f�r anv�ndningsfallslogik, inkl navigering och tillst�ndshantering. || !SpringSource || 2.0.8 || Nedladdas mha maven || http://www.springsource.org/webflow samt [Anvisningar_Anslutningsskikt_Webb.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/JavaEE/Anvisningar_Anslutningsskikt_Webb.doc ) || BA ||
|| Velocity  || Javabaserat template ramverk|| - || 1.x || http://velocity.apache.org/ || http://velocity.apache.org/ || S ||
|| XForms/Orbeon || Orbeon �r en open source engine f�r XForms-standarden. || Orbeon || 3.7 >= || http://www.orbeon.com || se [formul�rhantering xforms](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Anslutningsskikt_formularhantering_XForms )http://www.orbeon.com || BA ||

### Javascript & Gr�nssnittsutveckling (se �ven [Riktlinjer f�r Javascript](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Riktlinjer_for_JavaScript ) samt [beslut RFC 37](https://github.com/Vastra-Gotalandsregionen//oppna-program/issues/detail?id=37 )) 
|| *Namn* || *Info* || *Leverant�r* || *Versioner* || *Download* || *Dokumentation* || *Status* ||
|| jQuery  || Javascriptramverk f�r anv�ndning vid webb utveckling|| jquery.com || 1.7 || http://docs.jquery.com/Downloading_jQuery || http://docs.jquery.com/ || S ||
|| jQuery plugins  || Godk�nda plugins till jQuery || jqueryui.com || - || http://jqueryui.com/download || http://jqueryui.com/demos/ || S ||
|| YUI || Javascriptramverk <br>Att anv�ndas vid utveckling baserad p� Liferay|| Yahoo || 3.x  || http://yuilibrary.com/download/yui3/ || http://yuilibrary.com/yui/docs/ || BA ||
|| Alloy  || Add on till YUI.<br>Att anv�ndas vid utveckling baserad p� Liferay || Liferay || Beroende p� Liferay portal server version eftersom den bundlade versionen anv�nds || http://alloy.liferay.com/download.php || http://alloy.liferay.com/deploy/api/ || BA ||
|| GWT  || Att anv�ndas endast under specifika omst�ndigheter (se �ven [issue 64](https://github.com/Vastra-Gotalandsregionen//oppna-program/issues/detail?id=64 )) || Google || GWT 2.6 || http://http://www.gwtproject.org/download.html || http://www.gwtproject.org/doc/latest/DevGuide.html || BA ||

### Ramverk f�r webbs�kerhet 
|| *Namn* || *Info* || *Leverant�r* || *Versioner* || *Download* || *Dokumentation* || *Status* ||
|| jSoup || Javaramverk f�r manipulering bl.a. av HTML DOM. <br>Ramverket skall anv�ndas f�r att motverka XSS attacker (se [|| Nedladdas mha maven (se exempel i[https://github.com/Vastra-Gotalandsregionen//oppna-program/issues/detail?id=52 RFC 52](https://github.com/Vastra-Gotalandsregionen//oppna-program/issues/detail?id#52 RFC 52])|| jSoup || 1.6 > ))|| http://jsoup.org/ || P ||

## Ramverk f�r Test 
|| *Namn* || *Info* || *Leverant�r* || *Versioner* || *Download* || *Dokumentation* || *Status* ||
|| JUnit || JUnit anv�nds f�r enhetstester || JUnit || 4.8.1 || Nedladdas mha maven || Doneness_Criterias och http://www.junit.org/ || S ||
|| QUnit || QUnit anv�nds f�r test av Javascript, see �ven [RFC 55](https://github.com/Vastra-Gotalandsregionen//oppna-program/issues/detail?id=55 ) || QUnit || 1.x || - || http://qunitjs.com/ || P ||
|| Sinon.JS || Sinon.JS anv�nds som Mockningsramverk vid test av Javascript, see �ven [RFC 61](https://github.com/Vastra-Gotalandsregionen//oppna-program/issues/detail?id=61 ) || Sinon.JS || 1.x || - || http://sinonjs.org/ || P ||

## �vriga Ramverk 
|| *Namn* || *Info* || *Leverant�r* || *Versioner* || *Download* || *Dokumentation* || *Status* ||
|| XMLUnit || XMLUnit anv�nds vid smart j�mf�relse av XML strukturer, see �ven [RFC 63](https://github.com/Vastra-Gotalandsregionen//oppna-program/issues/detail?id=63 ) || XMLUnit || 1.4 || - || http://xmlunit.sourceforge.net/ || S ||

# TODO's 
 1.  F�rtydliga anv�ndning av prioriteringsf�ltet, t ex:
  * *low*: F�r framtiden, avvakta denna RFC
  * *medium*: Default prio
  * *high*: Verksamhetskritiskt projekt som skall starta inom kort beh�ver denna RFC f�r att n� sina verksamhetskritiska m�l
  * *critical*: Verksamhetskritiskt projekt som �r i sin slutfas med kan inte leverera utan att denna RFC godk�nns
 1.  Listan f�r *Ramverk f�r Javautveckling* b�r delas upp i ett separat f�r web-ramverk och ett f�r resten.
 1.  B�rja skissa p� governance process och r�d BILDER!!!
  * anv�nd issue-mekanismen f�r att f�r in f�r�ndringsunderlag...
 1.  Prata med Anders om listan ovanf�r, specifikt *Ramverk f�r Javautveckling*
  * Utg� fr�n superpom'en
 1.  RFC
  * Varf�r ett nytt ramverk / version av ramverk? (inf�r kategorisering)
  * Ers�tter n�got befintligt / motivera varf�r duger inte det som vi redan har ?
  * Vad inneb�r det att inf�r af�r�ndringen? (Licenskostnad, Risker, Utbildning, Tester, Migreringsarbete av befintlig kod, "whats the business case ?"
  * Tillhandah�ll l�nk f�r hur man ans�ker om att f�r�ndra ovanst�ende lista.
