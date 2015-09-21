



*Denna sida är under arbete*

# Innehåll 


* Innehåll 
* Syfte 
* Undantag 
* Format / Förklaring 
* Gruppering av mjukvara 
 * Konfigureringshantering 
 * Kontinuerlig integration 
 * Runtimemiljö 
 * Utvecklingsmiljö 
 * Ramverk för Kommunikation/webservices/rest/xml/RSS 
  * SOAP-baserad Web Service ([JAX-WS](http://jcp.org/en/jsr/summary?id=224 )) 
  * REST-baserad Web Service ([JAX-RS](http://jcp.org/en/jsr/summary?id=311 )) 
  * RSS / ATOM [ATOM (Syndicate Format)](http://www.ietf.org/rfc/rfc4287.txt ) [ATOM (Publishing Format)](http://www.ietf.org/rfc/rfc5023.txt )
  * XML-binding ([JAXB](http://jcp.org/en/jsr/detail?id=222 ))
  * JSon-binding 
  * HTTP-client 
 * Ramverk för Javautveckling 
  * Serverutveckling 
  * Javascript & Gränssnittsutveckling (se även [Riktlinjer för Javascript](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Riktlinjer_for_JavaScript ) samt [beslut RFC 37](https://github.com/Vastra-Gotalandsregionen//oppna-program/issues/detail?id=37 )) 
  * Ramverk för webbsäkerhet 
*52 RFC 52])|| jSoup || 1.6 >
 * Ramverk för Test 
 * Övriga Ramverk 
* TODO's 

# Syfte  

Syftet med denna förteckning är att:

  * Hjälpa projektmedlemmar att snabbt se vilka komponenter som ska användas.
  * Hjälpa projektmedlemmar att hitta dokumentation runt olika komponenter.
  
# Undantag 
  * Om ett projekt av någon anledning önskar ett undantag från dessa regler. T.ex. vill använda en programvara som inte är med i nedanstående lista eller en programvara / teknik på ett annat sätt än föreskrivet så är det möjligt att skicka in en [RFC (Request For Change)](https://github.com/Vastra-Gotalandsregionen//oppna-program/issues/list ) som då behandlas av Governance Council enligt definierad [Governance process](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Governance ).

# Format / Förklaring  

| *Namn* | *Namnet på komponenten* |
| --- | --- |
| Info | Kort info om komponenten|
| Leverantör | Komponentens leverantör eller open source organsation. |
| Versioner | De versioner av komponenten som har testats inom ramen för RA. |
| Download | URL där komponenten kan laddas ned ifrån. |
| Dokumentation | URL där man hittar dokumentation och användarguider. |
| Status | (B)Bevakning, (P)Pilotstatus, (BA)Begränsad användning,(S)Standard, (U)Under utfasning, (X)Utfasad.|


| *Status* | *Förklaring* |
| --- | --- |
| (B)Bevakning | Inget aktivt arbete men av intresse att hålla under bevakning. Ingen garanti för att det kommer att upphöjas till status standard. | 
| (P)Pilotstatus | Att beaktas som "experimental"/utprovning. Ett utpekat projekt provar tekniken/produkten begränsad omfattning. Ingen garanti för att det kommer att upphöjas till status standard. | 
| (BA)Begränsad användning | Får endast användas efter godkännande av Governance Council. | 
| (S)Standard | Utpekad version av en viss mjukvara som är godkänd för användning. | 
| (U)Under utfasning | Att betraktas som  "declining". Gammal version eller hela mjukvaran skall ersättas när lämpligt tillfälle ges. Ingen nyutveckling tillåts men kan fortsatt användas i förvaltning i begränsad omfattning. Skall under normala förhållande vara utfasad senast 18 månader efter det att beslut om utfasning tagits. | 
| (X) Utfasad | Får inte längre användas. | 

# Gruppering av mjukvara 

## Konfigureringshantering 
| *Namn* | *Info* | *Leverantör* | *Versioner* | *Download* | *Dokumentation* | *Status* |
| --- | --- | --- | --- | --- | --- | --- |
| Subclipse | Alternativ eclipseplugin för subversion | Tigris.org |  | http://subclipse.tigris.org/ | http://subclipse.tigris.org/ | S |
| Subversion | Versionshanteringssystem - finns ett antal olika klienter - se nedan. | Tigris.org | 1.6.x | http://subversion.tigris.org/getting.html (se även dokumentet [  Anvisningar_Verktyg_Subversion.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/Generellt/Konfigurationshantering/Anvisningar_Verktyg_Subversion.doc ) för olika klienter) | http://subversion.tigris.org samt dokumentet [  Anvisningar_Verktyg_Subversion.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/Generellt/Konfigurationshantering/Anvisningar_Verktyg_Subversion.doc ). | S |
| Subversive | Eclipseplugin för subversion | Eclipse |  | http://www.eclipse.org/subversive/ | http://www.eclipse.org/subversive/ samt dokumentet [  Anvisningar_Verktyg_Subversion.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/Generellt/Konfigurationshantering/Anvisningar_Verktyg_Subversion.doc ). | S |

## Kontinuerlig integration 
| *Namn* | *Info* | *Leverantör* | *Versioner* | *Download* | *Dokumentation* | *Status* |
| --- | --- | --- | --- | --- | --- | --- |
| Jenkins | CI-verktyg som används för att bygga javaprojekt kontinuerligt | jenkins-ci | >1.395 | http://mirrors.jenkins-ci.org/war/latest/jenkins.war | http://wiki.jenkins-ci.org/display/JENKINS/Use+Jenkins | S |

## Runtimemiljö 
| *Namn* | *Info* | *Leverantör* | *Versioner* | *Download* | *Dokumentation* | *Status* |
| --- | --- | --- | --- | --- | --- | --- |
| !WebSphere Application Server | Applikationsserver | IBM | 6.1 |  | http://www-01.ibm.com/software/webservers/appserv/was/ | U |
| !WebSphere Portal Server | Portalserver | IBM | 6.1 |  | http://www-01.ibm.com/software/websphere/portal/ | U |
| Apache Tomcat | Applikationsserver | Apache | 6.0.x |  | http://tomcat.apache.org/download-60.cgi | S |
| Liferay Portal Server | Portalserver | Liferay | 5.2 CE |  | http://www.liferay.com/ | U |
| Liferay Portal Server | Portalserver | Liferay | 6 EE |  | http://www.liferay.com/ | S |

## Utvecklingsmiljö 
| *Namn* | *Info* | *Leverantör* | *Versioner* | *Download* | *Dokumentation* | *Status* |
| --- | --- | --- | --- | --- | --- | --- |
| Maven | Byggverktyg | Apache | 3.0.4 | http://maven.apache.org | http://maven.apache.org samt  [ Anvisningar_Utvecklingsmiljo ]  ( Anvisningar_Utvecklingsmiljo )  | S |
| Maven | Byggverktyg | Apache | 2.2.1 | http://maven.apache.org | http://maven.apache.org samt  [ Anvisningar_Utvecklingsmiljo ]  ( Anvisningar_Utvecklingsmiljo )  | U |
| Eclipse | IDE | Eclipse | 3.6.x (Helios) | http://www.eclipse.org/downloads | Se http://www.eclipse.org,  [sätta upp systemet i Eclipse](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Utvecklingsmiljo#Sätta_upp_systemet_i_Eclipse ) samt [anpassningar av Eclipse](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anpassningar_av_VGRs_utvecklingsmiljo ) för hur man konfigurerar Eclipse och installerar standard pluginer. | S |
| Tomcat | Applikationsserver för utveckling/test | Apache | 6.0.x | http://tomcat.apache.org/ | http://tomcat.apache.org/ samt  [ Anvisningar_Utvecklingsmiljo ]  ( Anvisningar_Utvecklingsmiljo )  och [Anvisningar_Anslutningsskikt_Webb.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/JavaEE/Anvisningar_Anslutningsskikt_Webb.doc ). | S |
| Liferay Portal Server | Portalserver | Liferay | 5.2 CE | http://www.liferay.com | | U |
| Liferay Portal Server | Portalserver (JSR 268) för utveckling/test. Körs på Tomcat (det finns en distribution där man laddar hem båda två bundlade). | Liferay | 6 EE | [Liferay 6 download](http://sourceforge.net/projects/lportal/files/Liferay%20Portal/6.0.5/liferay-portal-tomcat-6.0.5.zip/download ) |  [ Anvisningar_Utvecklingsmiljo ]  ( Anvisningar_Utvecklingsmiljo )  och [Anvisningar_Anslutningsskikt_Portlet.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/JavaEE/Anvisningar_Anslutningsskikt_Portlet.doc ). | S |

## Ramverk för Kommunikation/webservices/rest/xml/RSS 
### SOAP-baserad Web Service ([JAX-WS](http://jcp.org/en/jsr/summary?id=224 )) 
| *Namn* | *Info* | *Leverantör* | *Versioner* | *Download* | *Dokumentation* | *Status* |
| --- | --- | --- | --- | --- | --- | --- |
| Apache CXF | Öppen källkods ramverk för service ramverk baserat på t.ex. JAX-WS | Apache | 2.4.x | Nedladdas mha maven | http://cxf.apache.org/ | P |
| Apache CXF | Öppen källkods ramverk för service ramverk baserat på t.ex. JAX-WS | Apache | 2.3.x | Nedladdas mha maven | http://cxf.apache.org/ | S |
| Apache CXF | Öppen källkods ramverk för service ramverk baserat på t.ex. JAX-WS | Apache | < 2.3 | Nedladdas mha maven | http://cxf.apache.org/ | U |

### REST-baserad Web Service ([JAX-RS](http://jcp.org/en/jsr/summary?id=311 )) 
| *Namn* | *Info* | *Leverantör* | *Versioner* | *Download* | *Dokumentation* | *Status* |
| --- | --- | --- | --- | --- | --- | --- |
| Apache CXF | Öppen källkods ramverk för service ramverk baserat på t.ex. JAX-RS | Apache | 2.4.x | Nedladdas mha maven | http://cxf.apache.org/ | P |
| Apache CXF | Öppen källkods ramverk för service ramverk baserat på t.ex. JAX-RS | Apache | 2.3.x | Nedladdas mha maven | http://cxf.apache.org/ | S |
| Apache CXF | Öppen källkods ramverk för service ramverk baserat på t.ex. JAX-RS | Apache | < 2.3 | Nedladdas mha maven | http://cxf.apache.org/ | U |

### RSS / ATOM [ATOM (Syndicate Format)](http://www.ietf.org/rfc/rfc4287.txt ) [ATOM (Publishing Format)](http://www.ietf.org/rfc/rfc5023.txt )
| *Namn* | *Info* | *Leverantör* | *Versioner* | *Download* | *Dokumentation* | *Status* |
| --- | --- | --- | --- | --- | --- | --- |
| Apache Abdera | Öppen källkods ramverk för RSS / Atom klienter | Apache | 1.1.x | Nedladdas mha maven | http://abdera.apache.org/ | S |

### XML-binding ([JAXB](http://jcp.org/en/jsr/detail?id=222 ))
| *Namn* | *Info* | *Leverantör* | *Versioner* | *Download* | *Dokumentation* | *Status* |
| --- | --- | --- | --- | --- | --- | --- |
| JAXB | Ramverk för XML-binding | Oracle | 2.1.x | Nedladdas mha maven | http://jaxb.java.net/ | S |
| StAX | Ramverk för strömande XML-binding | Oracle | - | Nedladdas mha maven | http://jcp.org/en/jsr/detail?id=173 | S |
| SAX | Ramverk för strömande XML-binding | Oracle | - | Nedladdas mha maven | - | S |
| XStream | Ramverk för XML-binding, motsvarar Jaxb| Thoughtworks | alla version | Nedladdas mha maven | http://xstream.codehaus.org/ | U |

### JSon-binding 
| *Namn* | *Info* | *Leverantör* | *Versioner* | *Download* | *Dokumentation* | *Status* |
| --- | --- | --- | --- | --- | --- | --- |
| Jackson | Ramverk för JSon-binding | - | 1.8.0 | http://wiki.fasterxml.com/JacksonDownload | http://jackson.codehaus.org/ | S |
| Jackson | Ramverk för JSon-binding | - | < 1.8.0 | http://wiki.fasterxml.com/JacksonDownload | http://jackson.codehaus.org/ | U |

### HTTP-client 
| *Namn* | *Info* | *Leverantör* | *Versioner* | *Download* | *Dokumentation* | *Status* |
| --- | --- | --- | --- | --- | --- | --- |
| Apache HttpComponents | HTTP anrop | Apache | 4.0.x | http://wiki.fasterxml.com/JacksonDownload | Enligt http://hc.apache.org/httpclient-3.x/ är "Commons HttpClient" projektet end of life och ersatt med [Apache HttpComponents](http://hc.apache.org/ ) projektet.<br> | S |


## Ramverk för Javautveckling 
| *Namn* | *Info* | *Leverantör* | *Versioner* | *Download* | *Dokumentation* | *Status* |
| --- | --- | --- | --- | --- | --- | --- |
| Spring Framework | Ramverk för lös koppling av komponenter/klasser genom dependency injection. | !SpringSource | 3.0.x | Nedladdas mha maven | http://www.springsource.org/ samt  [ Anvisningar_Verksamhetsskikt ]  ( Anvisningar_Verksamhetsskikt )  | S |
| Spring Framework | Ramverk för lös koppling av komponenter/klasser genom dependency injection. | !SpringSource | <= 2.5.6 | Nedladdas mha maven | http://www.springsource.org/ samt  [ Anvisningar_Verksamhetsskikt ]  ( Anvisningar_Verksamhetsskikt )  | U |
| Spring Ldap | Webbramverket Spring Ldap används för underlätta åtkomst mot Ldap-kataloger. | !SpringSource | 1.3.0 | Nedladdas mha maven|  | S |
| JPA | Java Persitence API - Används för kommunikation med db | Nedladdas mha maven | 2.0.x  |  | http://en.wikipedia.org/wiki/Java_Persistence_API | S |
| Hibernate | Implementation av JPA | JBoss | 3.4.x | http://www.hibernate.org/ | http://www.hibernate.org/ | S |


### Serverutveckling 
| *Namn* | *Info* | *Leverantör* | *Versioner* | *Download* | *Dokumentation* | *Status* |
| --- | --- | --- | --- | --- | --- | --- |
| Facelets | En renderingsteknik för JSF som bygger på XHTML-templates. | java.net | 1.1.14 | Nedladdas mha maven | https://facelets.dev.java.net/ samt [Anvisningar_Anslutningsskikt_Webb.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/JavaEE/Anvisningar_Anslutningsskikt_Webb.doc ) | BA |
| JSF | Java Server Faces, Standard/ramverk för webbutveckling (MVC) inom Java EE. | Sun | 1.2 | Nedladdas mha maven Suns RI är den implemenetation som används. | http://www.jcp.org/en/jsr/detail?id=127 samt [Anvisningar_Anslutningsskikt_Webb.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/JavaEE/Anvisningar_Anslutningsskikt_Webb.doc ) | BA |
| JSP  | Java Server Pages, vynderings teknologi | Oracle | 2.0 | - | [JSP technology](http://www.oracle.com/technetwork/java/javaee/jsp/index.html ) | S |
| Portlet-Api | Används för utveckling av portlets. (JSR-268) | Nedladdas mha maven | 2.0 |  | [Spring Dokumentation](http://www.springsource.org/spring-framework#documentation ) <br> http://jcp.org/en/jsr/detail?id=268 <br> Anvisningar_Utvecklingsmilo_Portlet  | S |
| Spring MVC | Model View Controller ramverk för webbutveckling | SpringSource | 3.0.x | - | [Spring Dokumentation](http://www.springsource.org/spring-framework#documentation ) | S |
| Spring portlet MVC | Model View Controller ramverk för portlet utveckling| SpringSource | 3.0.x | - | [Spring Dokumentation](http://www.springsource.org/spring-framework#documentation ) | S |
| Spring Webflow (SWF) | Webbramverket Spring Webflow används för användningsfallslogik, inkl navigering och tillståndshantering. | !SpringSource | 2.0.8 | Nedladdas mha maven | http://www.springsource.org/webflow samt [Anvisningar_Anslutningsskikt_Webb.doc](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Teknisk_arkitektur/Systemutveckling/JavaEE/Anvisningar_Anslutningsskikt_Webb.doc ) | BA |
| Velocity  | Javabaserat template ramverk| - | 1.x | http://velocity.apache.org/ | http://velocity.apache.org/ | S |
| XForms/Orbeon | Orbeon är en open source engine för XForms-standarden. | Orbeon | 3.7 >= | http://www.orbeon.com | se [formulärhantering xforms](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Anslutningsskikt_formularhantering_XForms )http://www.orbeon.com | BA |

### Javascript & Gränssnittsutveckling (se även [Riktlinjer för Javascript](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Granssnitt_Riktlinjer_for_JavaScript ) samt [beslut RFC 37](https://github.com/Vastra-Gotalandsregionen//oppna-program/issues/detail?id=37 )) 
| *Namn* | *Info* | *Leverantör* | *Versioner* | *Download* | *Dokumentation* | *Status* |
| --- | --- | --- | --- | --- | --- | --- |
| jQuery  | Javascriptramverk för användning vid webb utveckling| jquery.com | 1.7 | http://docs.jquery.com/Downloading_jQuery | http://docs.jquery.com/ | S |
| jQuery plugins  | Godkända plugins till jQuery | jqueryui.com | - | http://jqueryui.com/download | http://jqueryui.com/demos/ | S |
| YUI | Javascriptramverk <br>Att användas vid utveckling baserad på Liferay| Yahoo | 3.x  | http://yuilibrary.com/download/yui3/ | http://yuilibrary.com/yui/docs/ | BA |
| Alloy  | Add on till YUI.<br>Att användas vid utveckling baserad på Liferay | Liferay | Beroende på Liferay portal server version eftersom den bundlade versionen används | http://alloy.liferay.com/download.php | http://alloy.liferay.com/deploy/api/ | BA |
| GWT  | Att användas endast under specifika omständigheter (se även [issue 64](https://github.com/Vastra-Gotalandsregionen//oppna-program/issues/detail?id=64 )) | Google | GWT 2.6 | http://http://www.gwtproject.org/download.html | http://www.gwtproject.org/doc/latest/DevGuide.html | BA |

### Ramverk för webbsäkerhet 
| *Namn* | *Info* | *Leverantör* | *Versioner* | *Download* | *Dokumentation* | *Status* |
| --- | --- | --- | --- | --- | --- | --- |
| jSoup | Javaramverk för manipulering bl.a. av HTML DOM. <br>Ramverket skall användas för att motverka XSS attacker (se [| Nedladdas mha maven (se exempel i[https://github.com/Vastra-Gotalandsregionen//oppna-program/issues/detail?id=52 RFC 52](https://github.com/Vastra-Gotalandsregionen//oppna-program/issues/detail?id#52 RFC 52])| jSoup | 1.6 > ))| http://jsoup.org/ | P |

## Ramverk för Test 
| *Namn* | *Info* | *Leverantör* | *Versioner* | *Download* | *Dokumentation* | *Status* |
| --- | --- | --- | --- | --- | --- | --- |
| JUnit | JUnit används för enhetstester | JUnit | 4.8.1 | Nedladdas mha maven | Doneness_Criterias och http://www.junit.org/ | S |
| QUnit | QUnit används för test av Javascript, see även [RFC 55](https://github.com/Vastra-Gotalandsregionen//oppna-program/issues/detail?id=55 ) | QUnit | 1.x | - | http://qunitjs.com/ | P |
| Sinon.JS | Sinon.JS används som Mockningsramverk vid test av Javascript, see även [RFC 61](https://github.com/Vastra-Gotalandsregionen//oppna-program/issues/detail?id=61 ) | Sinon.JS | 1.x | - | http://sinonjs.org/ | P |

## Övriga Ramverk 
| *Namn* | *Info* | *Leverantör* | *Versioner* | *Download* | *Dokumentation* | *Status* |
| --- | --- | --- | --- | --- | --- | --- |
| XMLUnit | XMLUnit används vid smart jämförelse av XML strukturer, see även [RFC 63](https://github.com/Vastra-Gotalandsregionen//oppna-program/issues/detail?id=63 ) | XMLUnit | 1.4 | - | http://xmlunit.sourceforge.net/ | S |

# TODO's 
 1.  Förtydliga användning av prioriteringsfältet, t ex:
  * *low*: För framtiden, avvakta denna RFC
  * *medium*: Default prio
  * *high*: Verksamhetskritiskt projekt som skall starta inom kort behöver denna RFC för att nå sina verksamhetskritiska mål
  * *critical*: Verksamhetskritiskt projekt som är i sin slutfas med kan inte leverera utan att denna RFC godkänns
 1.  Listan för *Ramverk för Javautveckling* bör delas upp i ett separat för web-ramverk och ett för resten.
 1.  Börja skissa på governance process och råd BILDER!!!
  * använd issue-mekanismen för att får in förändringsunderlag...
 1.  Prata med Anders om listan ovanför, specifikt *Ramverk för Javautveckling*
  * Utgå från superpom'en
 1.  RFC
  * Varför ett nytt ramverk / version av ramverk? (inför kategorisering)
  * Ersätter något befintligt / motivera varför duger inte det som vi redan har ?
  * Vad innebär det att inför aförändringen? (Licenskostnad, Risker, Utbildning, Tester, Migreringsarbete av befintlig kod, "whats the business case ?"
  * Tillhandahåll länk för hur man ansöker om att förändra ovanstående lista.
