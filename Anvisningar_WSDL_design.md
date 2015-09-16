



# Introduktion 
H�r beskrivs hur WSDL (Web Services Description Language) ska designas f�r att uppn� interoperabilitet enligt WS-I Basic Profile samt en strategi f�r versionering av tj�nster.

Not: versionering av WSDL �r n�ra f�rknippat med versionering av XML-scheman, vilket beskrivs  [ h�r ]  ( h�r ) (Anvisningar_Versionering_XMLSchema).

H�r �r en kort �versikt �ver de designregler som ska f�ljas f�r WSDL. Mer detaljer f�ljer i senare stycken.

  * WS-I Basic Profile ska f�ljas f�r att s�kra interoperabilitet. _Not 1: nuvarande version av Basic Profile: 1.1. Not 2: WSDL-mallen i Eclipse 3.4 f�ljer BP 1.1 - dock kan egna till�gg bryta mot BP 1.1 utan att valideringen uppt�cker det._
  * Alla Web Services skall utvecklas enligt "contract-first"-principen, dvs man skall utg� ifr�n en WSDL-fil och ett eller flera XML-scheman och generera kod utifr�n dessa ist�llet f�r tv�rtom. 
  * Meddelandetyper samt element ska deklareras i frist�ende XML-scheman och importeras till en WSDL i types-sektionen. 
  * Versionering av en WSDL ska f�lja principen om "kompatibel evolution" vilket i korthet inneb�r att existerande klienter inte ska p�verkas av mindre �ndringar som �r b�de bak�t- och fram�tkompatibla. Icke-kompatibla �ndringar resulterar i en ny WSDL och en ny service-endpoint.

Se PoC _schema-versioning_ f�r konkreta exempel p� hur versionshanteringen av web services och XML Scheman ser ut i praktiken. �vriga regler syns �ven i referensapplikationen _addressbook_.

# Referenser 
## Normativa 
WSDL: http://www.w3.org/TR/wsdl

WS-I Basic Profile: http://www.ws-i.org/deliverables/workinggroup.aspx?wg=basicprofile

XML Namespaces: http://www.w3.org/TR/xml-names/

XML Schema: http://www.w3.org/XML/Schema

## Bakgrundsinformation 
Designing and versioning compatible Web services: http://www.ibm.com/developerworks/websphere/library/techarticles/0705_narayan/0705_narayan.html

Best Practices for WSDL Versioning: http://blogs.iona.com/sos/2007/04/design_for_success_best_practi.html

WSDL interoperabilitet med "document-literal-wrapped": http://pzf.fremantle.org/2007/05/handlign.html

# Versionering av WSDL 
En versionsstrategi �r v�sentlig f�r att kunna ha en effektiv evolution av Webservices. Mindre �ndringar m�ste inte n�dv�ndigtvis inneb�ra att alla befintliga klienter till en webservice m�ste uppgraderas. Skulle �ndringar inneb�ra att klienter beh�ver uppgraderas beh�vs det �nd� en strategi f�r att gradvis fasa �ver klienter till en ny versionen av en webservice. 
 ## Versionsnummer 

Versionsm�nstret som ska anv�ndas �r *major.minor*. Exempel: 1.0

Detta versioneringsm�nster g�ller f�r b�de WSDL och importerade XML-scheman (se dock mer om scheman  [ h�r ]  ( h�r ) (Anvisningar_Versionering_XMLSchema)). Semantiken f�r versionssiffrorna �r:
  * Uppgradering av minor-versionen inneb�r kompatibla f�r�ndringar, dvs att existerande webservice-klienter inte beh�ver uppdateras. Det finns i praktiken endast tv� typer av f�r�ndringar som faller inom denna kategori: 
    * En ny operation p� WSDLen.
    * Ett nytt, icke-obligatoriskt element n�gonstans i meddelandet. 
  * Uppgradering av major-versionen inneb�r icke-kompatibla f�r�ndringar. Detta inneb�r drifts�ttning av en ny webservice-endpoint f�r nya klienter. �tminstone under en �verg�ngsperiod kommer detta inneb�ra att flera versioner av samma tj�nst �r driftsatt. Om existerande klienter ska g� mot den nya webservice-endpointen m�ste de uppdateras. Ur ett konfigurationshanteringsperspektiv inneb�r detta att en underh�llsbranch beh�ver skapas i k�llkodshanteringssystemet (exempelvis Subversion) f�r den tidigare major-versionen av tj�nsten.
  * Om en WSDL importerar ett XML-schema d�r en major-uppgradering gjorts inneb�r det att �ven WSDL:ens major-version m�ste stegas upp.
  * Major-versionen ska vara del av targetNamespace f�r WSDL:en: `urn:AddressServices.wsdl.core.vgr.se:v1`
  * Fullst�ndigt versionsnumret ska anges i en documentation-tag direkt efter rot-elementet: `<wsdl:documentation>Version: 1.1</wsdl:documentation>`
  * Importerade XML-scheman ska ha egna targetNamespace's, skilda fr�n WSDL:ens targetNamespace (f�r att till�ta separat versionering).
  * Filnamnet f�r en WSDL-fil ska inte inneh�lla n�gon versionssiffra. Bakgrunden �r att bara en version �r aktuell f�r en utvecklingsbranch i k�llkodshanteringssystemet. Detta inneb�r �ven att WSDL-filens namn inte beh�ver �ndras i byggsystemet vid uppversionering. F�r XML-scheman �r detta annorlunda, d�r m�ste versionssiffran ing� i filnamnet pga versionsstrategin.
  * I adressen till web servicen skall major-versionen ing�, s� att man kan deploya en ny major-version p� en annan adress. Ex: 'http://localhost:8080/addressbook-address-module-intsvc/services/AddressServiceV1'

## Exempel 
Med dessa filer:

  * !AddressServices.wsdl
  * !AddressEntry_V1.xsd
  * !Category_V1.xsd

ser WSDL:en _!AddressServices_ ut som:

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_WSDL_design_WSDL.png)

 # Anpassningar f�r interoperabilitet  
H�r beskrivs m�nster som ska anv�ndas f�r att uppfylla Basic Profile samt maximera interoperabilitet.
Not: g�ller Basic Profile 1.1
##  Interoperabilitet f�r "wrapped-mode" av document-literal 
Rot-elementet i ett operation-input-message ska ha samma namn som operationen det anv�nds i och eventuellt output-message ska namnges som operationen f�ljt av _Response_. Varje message skall ha en enda wsdl:part som heter _parameters_.
Rot-elementet ska definieras i ett importerat s� kallat gr�nssnittsschema och referera en komplex-typ fr�n samma eller ett annat schema.

![](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/bilder/RA/Anvisningar_WSDL_design_WSDL_Wrapped.png)
