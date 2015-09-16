



# Inledning  

F�ljande generella rekommendationer/regler skall g�lla f�r XML schema-design (detaljer f�ljer nedan):

  * Namngivningskonventioner: !UpperCamelCase f�r typer, som �ven skall ha suffixet 'Type' och lowerCamelCase f�r attribut och element. F�r namespaces anv�nds f�ljande standard: `urn:<mainType>.schema.<tj�nstedom�n>.vgr.se:v1`.
  * Element eller attribut: Anv�nd element f�r information och attribut endast f�r metadata.
  * XML-schema design pattern: Venetian Blind
  * XML-schema fil-struktur: Gruppera typer som h�r ihop i samma schema (p� samma s�tt som javaklasser grupperas i paket). Vid nya minor-versioner m�ste alla nya element hamna i separata scheman med andra namespaces, se versionshantering nedan.

F�ljande riktlinjer g�llande versionshatering skall g�lla:

  * Versioneringsstandard: *<major.minor>*
  * Versionsdeklaration: Target-namespace skall inneh�lla major-versionen. Hela versionsnumret anges i attributet "version" i schemat.
  * Namespaces i instans-dokument: elementFormDefault skall vara satt till 'qualified' i alla scheman.
  * xsd:any f�r att uppn� fram�tkompatibilitet: Anv�nd xsd:any-element som "placeholder" f�r framtida, icke-obligatoriska element: `<xsd:any processContents#"lax" minOccurs"0" maxOccurs#"unbounded" namespace"##other"/>`

# Rekommendationer  
## Generella rekommendationer 
### Namngivningskonventioner 

Att ha en generell strategi f�r namngivning underl�ttar l�sning av schman. Rekommendationen �r !UpperCamelCase f�r typer, som �ven skall suffixas med 'Type'. F�r element och attribut rekommenderas lowerCamelCase. Exempel:

    <complexType name="AddressEntryType">
    		<sequence>
    			<element name#"entryId" minOccurs"1" maxOccurs="1"
    				type="long" />
    			<element name#"name" minOccurs"1" maxOccurs="1"
    				type="string" />
    			<element name#"street" minOccurs"0" maxOccurs="1"
    				type="string" />
    			<element name#"city" minOccurs"0" maxOccurs="1"
    				type="string" />
    			<element name#"category" minOccurs"1" maxOccurs="1"
    				type="cg:CategoryType" />
    			<any namespace#"##any" processContents"lax" />
    		</sequence>
    	</complexType>
     <xsd:element name#"address" type"tns:AddressEntryType"/>
    

Namespaces skall f�lja f�ljande konvention:

`urn:<mainType>.schema.<tj�nstedom�n>.vgr.se:v1`

d�r `<mainType>` �r huvudtypen i schemat eller ett passande samlingsnamn f�r de typer som definieras. Exempel:

`urn:AddressEntry.schema.core.vgr.se:v1`

D�p schema-filen till `<typ>_v<major>.xsd`, ex `AddressEntry_v1.xsd`.

Se mer om versionshantering nedan.

### Element eller attribut? 

Anv�nd alltid element f�r information och attribut f�r att annotera informationen med metadata. Detta innb�r i praktiken att all information som en m�nniska skulle kunna t�nkas vara intresserad av ska hamna i element medan metadata som beh�vs d� XMLen skall processas i kod skall "d�ljas" i attribut.

### XML-schema design pattern 

Det design pattern som rekommenderas f�r XML scheman �r det som kallas "Venetian Blind".

Venetian Blind design inneb�r att man f�ljer dessa regler:

  * Den interna strukturen i ett meddelande byggs upp med hj�lp av globalt deklarerade typer.
  * Endast root-elementet �r deklarerat som ett globalt element. I web service-fallet inneb�r det att request och response-elementen �r globalt deklarerade element medan resten �r typer.
    * Not: I vissa fall kan �ven andra element �n request och response beh�va vara globala, t ex anv�nds element-referenser till globala element i importerade scheman f�r att st�dja versioneringsstrategin, se nedan.

F�rdelen med detta design pattern �r att man maximerar m�jligheterna till �teranv�ndning, eftersom alla typer �r globala.

F�r att st�dja versioneringsstrategin (se nedan) skall elementFormDefault vara satt till 'qualified' i alla scheman.

Exempel:


       <complexType name="ContactType">
        	<sequence>
        		<element name#"id" type"tns:ContactIdType"/>
        		<element name#"name" type"string"/>
        		<element name#"category" type"tns:CategoryType"/>
        		<element name#"address" type"tns:AddressType"/>
        	</sequence>
        </complexType>
    
        <simpleType name="ContactIdType">
        	<restriction base="long"></restriction>
        </simpleType>
    
        <complexType name="CategoryType">
        	<sequence>
        		<element name#"name" type"string"/>
        	</sequence>
        </complexType>
    
        <complexType name="AddressType">
        	<sequence>
        		<element name#"street" type"string"/>
        		<element name#"city" type"string"/>
        	</sequence>
        </complexType>
        
        <element name#"contact" type"tns:ContactType"/>
    
    

I ovanst�ende exempel blir typerna !ContactType, !ContactIdType, !CategoryType samt !AddressType �teranv�ndbara.

### XML-schema fil-struktur 

Anv�nd en fil per schema, dvs anv�nds ett och samma targetNamespace endast i en schema-fil. Deklarera globala typer f�rst och globala element p� slutet. Gruppera typer/element som h�r ihop i samma schema, ungef�r som javaklasser grupperas i paket. 

Anv�nd minst tv� scheman f�r varje 'tj�nst', ett f�r �teranv�ndbara typer (och vid behov tillh�rande element) samt ett gr�nssnittsschema, som �r kopplat till en specifik tj�nst och inneh�ller dess request och response-element och, vid behov, typer. Vid en ny minor-version m�ste alla ut�kningar definieras i egna scheman som importeras, se mer om versionshantering nedan.

## Versionshantering 
### Fram�t- och bak�tkompatibilitet 

Begreppen bak�t- och fram�tkompatibilitet beskriver vilka f�r�ndringar som �r m�jliga att introducera utan att alla klienter beh�ver �ndras:

  * Bak�tkompatibilitet inneb�r m�jligheten f�r en klient att forts�tta skicka gamla versioner av ett meddelande, trots att tj�nsten har uppgraderats till en nyare version. Det vill s�ga den som implementerar tj�nsten p� serversidan m�ste kunna hantera �ven den gamla meddelandeversionen.
  * Fram�tkompatibilitet inneb�r m�jligheten f�r en klient att kunna ta emot nya versioner av ett meddelande med samma resultat som tidigare.

I normalfallet medf�r alla �ndringar en f�r�ndring i implementationen av tj�nsten p� serversidan (vi tar h�r inte upp fallet d� klienten uppdateras men inte servern, detta scenario kan f�rekomma i integrationssammanhang men b�r vara mindre vanligt), vilket inneb�r att bak�tkompatibilitet generellt sett �r enklare att uppn� �n fram�tkompatibilitet.

I praktiken finns det bara en typ av f�r�ndring som uppfyller ovanst�ende: till�gg av nya, icke-obligatoriska element.
### Versioneringsstandard 

F�r att f� enhetlighet �r det viktigt att samma principer f�r versionering anv�nds i alla XML Scheman. Versionsnumreringen skall vara uppdelad i tv� delar; majorversion och minorversion.

En uppr�kning av respektive delversion beror p� vilken typ av f�r�ndring som g�rs och vem som ber�rs av f�r�ndringen.

  * Uppr�kning av huvudversion: Stora och/eller strukturella f�r�ndringar i aktuellt schema j�mf�rt med versionen innan. Dessa f�r�ndringar bryter mot bak�t-/fram�tkompatibiliteten.
  * Uppr�kning av underversion: Mindre f�r�ndring som �r b�de fram�t- och bak�tkompatibel f�r klienten j�mf�rt med versionen innan. Vanligtvis till�gg av icke-obligatoriska element n�gonstans i fr�gan eller svaret.

Om en "major" version r�knas upp, s� "nollst�lls" minor-versionen, exempel:

  * "1.5" -> "2.0"

### Versionsdeklaration 

Endast major-versionen skall �terspeglas i schemats targetNamespace. I versions-attributet skall schemats hela versionnummer �terfinnas.

Ex f�r ett schema med version 1.2:


    <schema xmlns="http://www.w3.org/2001/XMLSchema"
    	targetNamespace="urn:AddressEntry.schema.core.vgr.se:v1"
    	xmlns:tns="urn:AddressEntry.schema.core.vgr.se:v1"
    	elementFormDefault="qualified"
    	attributeFormDefault="unqualified"
    	version="1.2">
    ...
    

Schemat sparas i en fil som suffixas `_v<major>`: !AddressEntry_v1.xsd

### Namespaces i instansdokument 

F�r att versioneringsstrategin skall fungera fullt ut �r det viktigt att alla element i instans-dokument �r namespace-qualified. Detta uppn�r vi genom att s�tta elementFormDefault till 'qualified' p� alla scheman.

Exempel:


    <xs:schema
    elementFormDefault="qualified" ...>
    

L�s mer h�r: http://www.xfront.com/HideVersusExpose.html

### xsd:any f�r att uppn� fram�tkompatibilitet 

F�r att uppn� fram�tkompatibilitet m�ste man "f�rbereda" sina XML scheman f�r detta redan i ursprungsversionen (det vill s�ga den version som de �ldre klienterna har genererats med). Det man kan �stadkomma p� detta vis �r m�jligheten att kunna l�gga p� ytterligare icke-obligatoriska element utan att de som validerar med en �ldre version av schemat f�r den sakens skull st�ter p� problem.

De klienter som �r intresserade av de nya elementen genererar om sin kod, medan �vriga klienter forts�tter fungera utan att p�verkas.

F�r att uppn� denna typ av fram�tkompatibilitet rekommenderar vi anv�ndandet av schema konstruktionen xsd:any sist i alla komplexa typer som ska kunna ut�kas:


    <xsd:complexType name="Person">
      <xsd:sequence>
        <xsd:element name#"firstName" type"xsd:string" />
        <xsd:element name#"lastName" type"xsd:string" />
        <xsd:any processContents#"lax" minOccurs"0" maxOccurs#"unbounded" namespace"##other"/>
      </xsd:sequence>
    </xsd:complexType>
    

Notera att, p� grund av Unique Particle Attribution-regeln i XML schema 1.0-specen m�ste namespace vara satt till "##other" p� any-elementet. Detta inneb�r att alla element som l�ggs till i den nya versionen m�ste definieras i ett eget XML schema (som importeras), vilken har ett annat targetNamespace �n schemat som ut�kas.


    <import namespace="urn:Category.schema.core.vgr.se:v1"
    	  schemaLocation="Category_V1.xsd"/>
    

Notera att det nya schemat �r i version 1.0, eftersom det f�ljer sin egen versionsnumrering. Namespacet �r specifikt f�r den nya Schema-typen och allts� skilt fr�n ursprungsschemats namespace.

Ursprungsschemat �ndras (utan att byta targetNamespace eller namn p� filen) s� att den komplexa typen refererar ett globalt element i det nya schemat.


    <xsd:schema
    targetNamespace="urn:Person.schema.core.vgr.se:v1"
    xmlns:xsd="http://www.w3.org/2001/XMLSchema"
    xmlns:adr="urn:AddressEntry.schema.core.vgr.se:v1"
    xmlns="urn:Person.schema.core.vgr.se:v1"
    version="1.1"
    elementFormDefault="qualified"
    attributeFormDefault="unqualified">
    ...
    <xsd:complexType name="Person">
      <xsd:sequence>
        <xsd:element name#"firstName" type"xsd:string" />
        <xsd:element name#"lastName" type"xsd:string" />
        <xsd:element ref="adr:address"/>
        <xsd:any processContents#"lax" minOccurs"0" maxOccurs#"unbounded" namespace"##other"/>
      </xsd:sequence>
    </xsd:complexType>
    ...
    

S� h�r ser det nya schemat, d�r det refererade address-elementet definieras, ut:


    <xsd:schema xmlns:xsd="http://www.w3.org/2001/XMLSchema"
    	targetNamespace="urn:AddressEntry.schema.core.vgr.se:v1"
    	xmlns:tns="urn:AddressEntry.schema.core.vgr.se:v1"
    	elementFormDefault#"qualified" version"1.0">
    
        <xsd:complexType name="AddressEntryType">
        	<xsd:sequence>
        		<xsd:element name#"street" type"xsd:string"/>
        		<xsd:element name#"city" type"xsd:string"/>
        		<xsd:any namespace#"##other" processContents"lax" minOccurs="0"
        			maxOccurs="unbounded"/>
        	</xsd:sequence>
        </xsd:complexType>
        
        <xsd:element name#"address" type"tns:AddressEntryType" nillable="true"/>
    </xsd:schema>
    
    
Notera att !AddressEntryType h�r i sin tur har en placesholder f�r nya ut�kningar. Detta g�r det m�jligt att i n�sta minor version ut�ka �ven denna typ.

Se PoC schema-versioning f�r ett konkret exempel p� hur versionshanteringen ser ut i praktiken.
### St�dning vid ny majorversion 

N�r en ny major-version sl�pps �r det l�mpligt att "st�da" lite i floran av scheman, som kan ha uppst�tt om ett antal minor-versioner har sl�ppts. D�r det �r l�mpligt g�r det bra att flytta in typer som tidigare definierats i egna scheman till huvudschemat, i exemplet ovan skulle t ex !AddressEntryType kunna flyttas in i person-schemat. Notera att den genererade java-klassen d� hamnar i ett annat java-paket (per default), s� vid migrering beh�ver man g�ra motsvarande "organize imports" i Eclipse f�r att l�sa upp detta problem (dock inneb�r en ny major-version troligen st�rre/andra f�r�ndringar �n s�).
### F�rdelar och nackdelar med versioneringsstrategin 

F�rdelar:

  * Det �r m�jligt att (transitivt) ut�ka en typ med nya, ickeobligatoriska element utan att alla klienter m�ste uppdateras.
  * Versioneringen p�verkar inte strukturen av versionerade komplexa typer. Det �r inte acceptabelt att en anv�ndare av version n givet en komplex typ skall beh�va l�sa n typdefinioner f�r att kunna f�rst� inneh�llet av version n av den komplexa typen.
  * Versioneringen p�verkar inte programmeringsmodellen dvs s� att versioneringen resulterar i en defragmentering av den logiska modell som representeras av schemat. Till�gg av nya element till ett schema skall transformeras till en variabel i motsvarande bindningsklass.

Nackdelar:

  * Alla typer som skall versioneras separat hamnar i egna schema-filer vilket g�r det kr�ngligt att l�sa/underh�lla schema-filerna.
  * Alla typer som skall versioneras separat hamnar i separata namespaces vilket default genererar bindningsklasser i skilda paket i java.

### Alternativa strategier 

Det finns n�gra alternativa strategier f�r att versionshantera XML Scheman och Web Services, i Designing and versioning compatible Web services beskrivs tre grundl�ggande strategier, som kan implementeras p� lite olika s�tt:

  1.  Kompatibelt XML schema design approach
  1.  Service adapter approach
  1.  Tillhandah�lla multipla versioner

Den valda versioneringsstrategin som beskrivs ovan �r en variant p� alt 1, som dessutom anv�nder sig av alt 3 (under en �verg�ngsperiod) f�r st�rre f�r�ndringar. Implementationsm�ssigt skiljer sig dock v�r approach fr�n den som beskrivs i artikeln, fr�mst kring hur man valt att uppfylla Unique Particle Attribution-regeln:

  * V�r approach inneb�r att vi uppfyller regeln genom att s�tta namespace=##other p� xsd:any-elementet. Detta inneb�r att alla nya element m�ste definieras i ett nytt schema som importeras. Strukturen i genererad kod p�verkas dock inte (mer �n att de nya java-klasserna hamnar i andra java-paket).
  * Den approach som beskrivs i artikeln uppfyller regeln genom att till�gg n�stlas i varandra a la "ryska dockor".
    * F�rdelen �r att man slipper l�gga alla ut�kningar i nya scheman.
    * Den avg�rande nackdelen �r att strukturen p� meddelandet och genererad kod f�r�ndras f�r varje ny minor-version. Programmeringsmodellen blir allts� p�verkad av versioneringsstrategin vilket bed�ms vara en avg�rande nackdel.

Alternativ 2 inneb�r att man med hj�lp av t ex XSLT-stylesheets transformerar inkommande meddelanden innan sj�lva tj�nsteimplementationen anropas. P� tillbakav�gen anv�nds transformering av svarsmeddelandet p� motsvarande vis. Denna approach har valts bort p� grund av de nackdelar som finns listade i artikeln:

  * Kr�ver att man kan "jacka in" en XSLT transformation innan/efter implementationen av servicen.
  * Det syns inte i WSDL/Schema att servicen �r kompatibel med �ldre versioner.
  * Transformeringen kan p�verka prestandan.
  * XSLT stylesheets m�ste underh�llas.

Alternativ 3 anv�nds som sagt f�r major-versioner, men rekommenderas inte f�r minor-versioner eftersom det inneb�r att man m�ste underh�lla m�nga samtidiga, snarlika versioner av samma tj�nst. F�r tj�nster som s�llan uppdateras, eller som bara har en klient kan detta vara ett t�nkbart alternativ �ven f�r mindre f�r�ndringar.
