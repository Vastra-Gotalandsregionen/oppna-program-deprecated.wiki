



# Inneh�ll  


* Inneh�ll 
* Introduktion 
* Vald XForms implementation 
 * Orbeon 
  * Features 

# Introduktion 

Standarden [XForms](http://www.w3.org/TR/xforms/ ) kan anv�ndas f�r formul�rhantering. Denna anvisning beskriver hur XForms skall anv�ndas, vilka implementationer som �r till�tna etc. 

# Vald XForms implementation  

## Orbeon 

Open Sourceprodukten [Orbeon](http://www.orbeon.com ) anv�nds idag som implementation/XForms-engine. Orbeon �r en ajax-baserad, serverside XForms-implementation. Detta inneb�r att st�d i browsern f�r XForms �r inte n�dv�ndigt.

### Features 
 
  * Har ett noscript-l�ge (med begr�nsad funktionalitet). 
  * Open Source 
  * Kommersiell support
  * Licens: LGPL

Orbeon best�r av f�ljande delar: 

  * XForms Engine 
  * XML pipeline Engine 
  * Page Flow Controller (PFC)
  * XForms builder (Alpha)

Vi anv�nder bara XForms Engine delen eftersom resten inte �r enligt XForms-standarden. Se mer om bakgrunden till beslutet om valet av Orbeon sam hur den skall anv�ndas i presentationen [XForms-utredning.pptx](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/reference-architecture/trunk/docs/Presentationer/XForms-utredning.pptx ). 
