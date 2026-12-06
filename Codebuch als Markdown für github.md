# CODEBUCH Datensatz Filmmusik

## Inhalt des Codebuchs

-   Ursprung und Datenerhebung
-   Nodes.csv (Nodelist)
-   Edges.csv (Edgelist)

## Ursprung und Datenerhebung

Die Erhebung des vorliegenden Netzwerks basiert auf der amerikanischen Online-Datenbank „Internet Movie Database“, die als die bekannteste Datenbank für Informationen rund um Filme, TV Shows, Serien oder Videospiele gilt (IMDb, o.J., o.S.). Die Daten wurden von der Gruppe Filmmusik im Sommer-Herbst 2026 erhoben, die Erhebung wurde dabei im Oktober 2026 fertiggestellt. Es wurden die Top 250 Filme des IMDb-Rankings mit weiteren Informationen erfasst, das Ranking für die Datenerhebung entspricht dem Stand vom 28.08.2026. Da sich das Top 250 IMDb-Ranking der Filme dynamisch ändern kann, war es wichtig, einen abgegrenzten Zeitrahmen festzulegen, auf den sich die Daten stützen.
Das Netzwerk ist ein ungerichtetes multimode-mode Netzwerk mit folgenden Akteuren: Filmen, Directors, Composers und Filmstudios.

## Die NODE-Attribute

**id**\
Die ID ist die eindeutige Identifikation jedes Knotens. Die IDs der Nodelist stimmen komplett mit den IDs der Edgelist überein. IDs werden mithilfe der ersten zwei Buchstaben von Vor-und Nachnamen (oder Teilnamen) eines Knotens und mit der richtigen Typisierungskategorie erstellt.

Die vier Knoten-Kategorien sind:

100 = film

200 = director

300 = composer

400 = studio

Beispiel ID: stsp200 für Steven Spielberg, der Director ist

**name**\
Ausgeschriebener Name des Knotens: Bei Personen Vor- und Nachname, bei Studios vollständiger Name und die Filme tragen den Originaltitel, so wie bei IMDb angegeben.

**type**\
Definiert den Typ des Knotens: es gibt die Typen film, director, composer und studio (werden auch durch die ID gekennzeichnet).

**oscar**\
Steht für gewonnene Oscars eines Films (nicht von Personen): entweder yes oder no. Es zählen nur Oscars im Bereich Filmmusik.

**oscar_nom**\
Steht für Oscar-Nominierungen (ausschließlich von Filmen und nicht von Personen): entweder yes oder no. Auch hier gilt nur der Oscar für Filmmusik.

**imdb_rating**\
IMDb steht für die amerikanische Online-Datenbank „Internet Movie Database“. Das Rating der Filme hat 1-10 Sterne. Es gibt ein unterschiedliche Gewichtung der Stimmgaben, aus denen sich das Rating zusammensetzt.

**year**\
Erscheinungsjahr des Films.

**genre**\
Das Film-Genre zB.: Thriller, Horror, Drama etc. Sind bei IMDb mehrere Genres einem Film zugeordnet zählt nur das Erstgenannte.

**studio**\
Name des Produktionsstudios hinter dem jeweiligen Film zB.: 20th Century Fox, Universial Pictures oder Columbia Pictures.

**sex**\
Das Geschlecht von Directors oder Composers.
m = male
f = female

**nationality**\
Nationalität von Composers, Directors. Bei Studios bedeutet ein Eintrag das Herkunftsland oder wo der Unternehmenssitz ist. zB.: USA, Germany, bei 2 Nationalitäten wird das Geburtsland der Person eingetragen.

**birthyear**\
Geburtsjahr von composer oder director zB.: 1975 oder 1940

**99 oder auch NA**\
Definiert fehlende Werte bei der Datenerhebung, zB bei sex oder birthyear eines Films.\
Leere Zellen in der Daten-Tabelle in github werden durch RStudio mit NA (not available) gelabelt.

## Die EDGE-Attribute

**id**\
Identische ID wie in der Nodelist zur Identifikation der Knoten.

**from (mit ID)**\
Verbindung von einem Knoten zu einem anderen.

**to (zu ID)**\
Verbindung von einem Knoten zu einem anderen.

**relationship**\
Es gibt verschiedene Beziehungsarten zwischen zwei Knoten, die relationship genannt werden.\
1 = zwischen film und director oder composer\
2 = zwischen composer und director\
3 = zwischen studio und film

**year**\
Das Jahr, indem eine Beziehung/Kooperation stattfand. Dabei zählt aber nur das Erscheinungsjahr des Films, an dem Personen oder das Studio beteiligt waren.
