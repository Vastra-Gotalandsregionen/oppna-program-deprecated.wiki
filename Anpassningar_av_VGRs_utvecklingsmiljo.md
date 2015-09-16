



# Anpassningar Eclipse för VGRs utvecklingsmiljö 

## Anpassningar av eclipse.ini 

  * -showLocation - Används för att visa namnet på ditt workspace i headern på eclipse
  * -Duser.name=<Change to your name in eclipse.ini> - Används för att kunna bestämma utvecklarens namn i @author i javadoc
  * -Xms128m och -Xmx512m - Används för att öka eclipse tillgänliga minne.

## Installerade pluginer i eclipse 

  * Subclipse (SVN klient) - http://subclipse.tigris.org/update_1.6.x
  * Spring IDE - http://www.springsource.com/update/e3.5
  * Checkstyle - http://eclipse-cs.sf.net/update
  * Findbugs - http://findbugs.cs.umd.edu/eclipse
  * ECLEmma (Code Coverage) - http://update.eclemma.org

## Anpassningar i workspacet 

Alla följande ändringar är gjorda under menyn Windows --> Preferences inne i Eclipse.

### Kodformatering 

  * General --> Appearance --> Colors and Fonts
    * Java --> Java Editor Text Font --> Consolas 14
    * Java --> Properties File Editor Text Font --> Consolas 14
    * !JavaScript --> !JavaScript Editor Text Font --> Consolas 14
    * Structured Text Editors --> Structured Text Editor Text Font --> Consolas 14
  * Java --> Code Style --> Formatter (Anpassning av Eclipse Style - du måste skapa en ny profil med New baserad på Eclipse Style)
    * Indentation --> General Settings --> Tab policy --> Use spaces
    * Indentation --> Indent --> Declarations within class body --> on
    * Indentation --> Indent --> Statements within 'switch' body --> on
    * Line wrapping --> General Settings --> Maximum line width --> 115
    * Comments --> Line width --> Maximum line width for comments --> 115
  * Java --> Code Style --> Clean Up (Anpassning av Eclipse Style - du måste skapa en ny profil med New baserad på Eclipse Style)
    * Code Organizing --> Formatter --> Format source code --> on
    * Code Organizing --> Formatter --> Remove trailing whitespace --> on
    * Code Organizing --> Formatter --> Correct indentation --> on
    * Code Organizing --> Imports --> Organize imports --> on
    * Code Style --> Control statements --> Use blocks in if/while/for/do statements --> on
  * Java --> Editor --> Save Actions
    * Perform the selected actions on save --> on
    * Format source code --> on
    * Additional actions --> on
  * Java --> Editor --> Save Actions --> Configure --> Additional actions
    * Code Organizing --> Formatter --> Remove trailing whitespace --> on
    * Code Organizing --> Formatter --> Correct indentation --> on
    * Code Style --> Control statements --> Use blocks in if/while/for/do statements --> on
    * Code Style --> Variable declarations --> Use modifier ‘final’ where possible --> off
    * Unnecessary Code --> Unused code --> Remove unused imports --> on
    * Unnecessary Code --> Unnecessary code --> Remove unnecessary ‘$NON-NLS$’ --> on
  * !JavaScript --> Code Style --> Formatter (Anpassning av Eclipse Style - du måste skapa en ny profil med New baserad på Eclipse Style)
    * Indentation --> General Settings --> Tab policy --> Use spaces only
    * Indentation --> Indent --> Statements within 'switch' body --> on
    * Line wrapping --> Line width and indentation levels --> Maximum line width --> 115
    * Comments --> Line width --> Maximum line width for comments --> 115
  * !JavaScript --> Code Style --> Clean Up (Anpassning av Eclipse Style - du måste skapa en ny profil med New baserad på Eclipse Style)
    * Code Style --> Control Statement --> Use blocks in if/while/for/do statements --> on
    * Code Organizing --> Formatter --> Format source code --> on
    * Code Organizing --> Formatter --> Remove trailing whitespace --> on
  * !JavaScript --> Editor --> Save Actions
    * Perform the selected actions on save --> on
    * Format source code --> on
    * Additional actions --> on
  * !JavaScript --> Editor --> Save Actions --> Additional actions --> Configure
    * Code Style --> Control statements --> Use blocks in if/while/for/do statements --> on
    * Code Organizing --> Formatter --> Remove trailing whitespace --> on
  * Web --> CSS Files
    * Creating files --> Encoding --> ISO 10646/Unicode(UTF-8)
  * Web --> CSS Files --> Editor
    * Formatting --> Line width --> 115
    * Fomatting --> Indent using spaces --> on
    * Fomatting --> Indentation size --> 2
  * Web --> HTML Files
    * Creating files --> Encoding --> ISO 10646/Unicode(UTF-8)
  * Web --> HTML Files --> Editor
    * Formatting --> Line width --> 115
    * Fomatting --> Indent using spaces --> Selected
    * Fomatting --> Indentation size --> 2
  * Web --> JSP Files
    * Creating files --> Encoding --> ISO 10646/Unicode(UTF-8)
  * XML --> XML Files
    * Creating files --> Encoding --> ISO 10646/Unicode(UTF-8)
  * XML --> XML Files --> Editor
    * Formatting --> Line width --> 115
    * Fomatting --> Indent using spaces --> Selected
    * Fomatting --> Indentation size --> 2
  * General --> Editors --> Text Editors
    * Insert spaces for tabs --> on
    * Show line numbers --> on
  * General --> Workspace
    * Text file encoding --> Other --> on
    * Text file encoding --> Other --> UTF-8
  * Usage Data Collector
    * Enable Capture --> off

### Templates 

  * Java --> Code Style --> Code Templates
    * Comments --> Overriding methods

    /**
     *@inheritDoc
    */
    

    * Comments --> Files
	Clicka på Edit och ta bort innehållet och tryck ok
	
    * Comments --> Types
	Se till att checkboxen "Automatically add comments...." är selekterad och tryck ok

    * Code --> New Java files -->

    ${filecomment}
    ${package_declaration}
    import org.slf4j.Logger;
    import org.slf4j.LoggerFactory;
    
    ${typecomment}
    ${type_declaration}
    

    * Code --> Class body -->

    private static final Logger LOGGER = LoggerFactory.getLogger(${type_name}.class);
    
    * Code --> Method body

    throw new UnsupportedOperationException("TODO: Implement this method");
    
    * Code --> Catch block body -->

    throw new RuntimeException("TODO: Handle this exception better", ${exception_var});
    
  * Java --> Editor --> Templates
    * Skapa ny template: logger
    * Använd följande pattern:

    private static final Log LOG = LogFactory.getLog(${enclosing_type}.class);
    
    * Skapa ny template: loglevel
    * Använd följande pattern:

    ${logger:var(org.apache.commons.logging.Log)}.${level}(${});
    
    ${cursor}
    
o  Skapa ny template: test

o  Använd följande pattern:

    @${testType:newType(org.junit.Test)}
    
    public void should${DoSomething}() throws Exception {
    // Given
    ${cursor}
    
    // When
    // Then
    }
    
### Pluginkonfiguration 

  * Checkstyle
    * General Settings --> Include rule names in violation message --> on
    * General Settings --> Include module id (if available) in violation message --> on
    * Global Check Configuration --> Create new…
      * Typ --> Remote Configuration
	  * Name (skriv ett valfritt namn)
      * Location --> https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/dev-environment/checkstyle/sun_checks_vgr.xml
	  * Tryck ok
      * Set as Default --> Activate
  * Jenkins
    * Jenkins base url --> http://portalutv.vgregion.se:8090/jenkins
    * Popup window when state changes to error? --> on
  * FindBugs
    * Java --> Findbugs --> analysis effort --> Maximal 

## Referenser 

  * http://andypalmer.com/2009/03/eclipse-workspace-template/
  * http://ivan.truemesh.com/archives/cat_programming_in_the_small.html
  * http://blogs.msdn.com/danielfe/archive/2003/11/24/51893.aspx
  * http://tkramar.blogspot.com/2008/06/create-new-eclipse-workspace-with-all.html
  * http://eclipse.dzone.com/news/effective-eclipse-custom-templ#viewSource
