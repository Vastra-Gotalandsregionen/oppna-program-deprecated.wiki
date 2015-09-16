
Hur mergar jag f�r�ndringar i en branch in i trunken

# Introduktion 
N�r man har gjort utveckling i en branch av ett projekt som man �ven vill ha �ver till trunken beh�ver man merga dessa tv�. Nedan f�ljer en kort beskrivning av hur man g�r till v�ga. Utf�rligare beskrivning [hittas h�r](http://svnbook.red-bean.com/nightly/en/svn.branchmerge.basicmerging.html#svn.branchemerge.basicmerging.reintegrate ).

# Beskrivning 

 1.  Checka ut hela projektet(inkl. trunk och branch)
 1.  G� in i �nskad branch och k�r f�ljande kommando: 'svn log --verbose --stop-on-copy'
 1.  I den listning som visas leta upp det revisionspann som skall mergas in. T.ex revsion 123 till HEAD.
 1.  G� tillbaka till trunk och k�r f�ljande kommando 'svn merge --revision <startRevision>:<slutRevision> svn://<din s�kv�g till branchen>', t.ex. 'svn merge --revision 123:HEAD svn://svn.vgregion.se/vgr/min-profil/branches/min-profil-liferay-5.2'
 1.  Verifiera att din lokal kopia (Working Copy) har f�tt in f�r�ndringarna fr�n branchen genom att k�ra 'svn stat'. Titta �ven i n�gon fil f�r att se att allt har blivit r�tt.
 1.  Commita in f�r�ndringarna i trunken mha 'svn commit -m"<Ett commit-meddelande>"'
