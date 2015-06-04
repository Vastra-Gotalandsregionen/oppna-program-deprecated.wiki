#labels Project-RA

# Innehåll 

 * labels Project-RA
 * Innehåll
 * Introduktion
 * Vald XForms implementation
  * Orbeon
   * Features


# Introduktion 

Standarden [XForms](http://www.w3.org/TR/xforms/) kan användas för formulärhantering. Denna anvisning beskriver hur XForms skall användas, vilka implementationer som är tillåtna etc. 

# Vald XForms implementation 

## Orbeon 

Open Sourceprodukten [Orbeon](http://www.orbeon.com) används idag som implementation/XForms-engine. Orbeon är en ajax-baserad, serverside XForms-implementation. Detta innebär att stöd i browsern för XForms är inte nödvändigt.

### Features 
 
  * Har ett noscript-läge (med begränsad funktionalitet). 
  * Open Source 
  * Kommersiell support
  * Licens: LGPL

Orbeon består av följande delar: 

  * XForms Engine 
  * XML pipeline Engine 
  * Page Flow Controller (PFC)
  * XForms builder (Alpha)

Vi använder bara XForms Engine delen eftersom resten inte är enligt XForms-standarden. Se mer om bakgrunden till beslutet om valet av Orbeon sam hur den skall användas i presentationen [XForms-utredning.pptx](http://oppna-program.googlecode.com/svn/reference-architecture/trunk/docs/Presentationer/XForms-utredning.pptx). 
