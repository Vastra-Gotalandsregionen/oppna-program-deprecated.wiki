
Hur mergar jag förändringar i en branch in i trunken

# Introduktion 
När man har gjort utveckling i en branch av ett projekt som man även vill ha över till trunken behöver man merga dessa två. Nedan följer en kort beskrivning av hur man går till väga. Utförligare beskrivning [hittas här](http://svnbook.red-bean.com/nightly/en/svn.branchmerge.basicmerging.html#svn.branchemerge.basicmerging.reintegrate ).

# Beskrivning 

 1.  Checka ut hela projektet(inkl. trunk och branch)
 1.  Gå in i önskad branch och kör följande kommando: 'svn log --verbose --stop-on-copy'
 1.  I den listning som visas leta upp det revisionspann som skall mergas in. T.ex revsion 123 till HEAD.
 1.  Gå tillbaka till trunk och kör följande kommando 'svn merge --revision <startRevision>:<slutRevision> svn://<din sökväg till branchen>', t.ex. 'svn merge --revision 123:HEAD svn://svn.vgregion.se/vgr/min-profil/branches/min-profil-liferay-5.2'
 1.  Verifiera att din lokal kopia (Working Copy) har fått in förändringarna från branchen genom att köra 'svn stat'. Titta även i någon fil för att se att allt har blivit rätt.
 1.  Commita in förändringarna i trunken mha 'svn commit -m"<Ett commit-meddelande>"'
