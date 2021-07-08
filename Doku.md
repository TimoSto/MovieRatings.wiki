# Dokumentation des Media-Entertainment-Dashboards
## Inhalt
* [Motivation und Gruppenorganisation](#MuG)  
  * [Motivation für das Thema MediaEntertainment](#MfdTME)  
  * [Organisation innerhalb der Gruppe](#OidG)
* [Datenquellen](#Datenquellen)  
  * [Covid-Zahlen](#Covid)  
  * [Film- und Serientrends](#TMDb)  
  * [Datenbank](#Datenbank)  
  * [Transformation der Daten](#Programm)  
    * [Bauen der Anwendung](#Build)
* [Überführung der Daten in ein Dashboard](#DashboardDaten) 
* [Designentscheidungen](#Design) 

<a name="MuG"/>

## Motivation und Gruppenorganisation

<a name="MfdTME"/>

### Motivation für das Thema MediaEntertainment
Unsere Gruppe hatte sich durch das gemeinsame Interesse an Filmen und Serien zusammengefunden, da wir alle fünf schon viel Zeit damit vor dem Bildschirm verbracht und eine gewisse Leidenschaft darin entdeckt haben. Gerade durch Corona hat dieses „Hobby“ einen neuen, höheren Stellenwert bekommen, weil viele sonstige Freizeitaktivitäten wegfielen.

Da wir nicht die einzigen Betroffenen der Pandemie sind, lag die Vermutung nahe, dass gerade jetzt viele Menschen eine Menge Zeit mit dem Gucken von Serien und Filmen verbringen. Zudem lassen sich viele verschiedene (Nutzer-)Daten dazu erfassen. Deswegen war unser ursprünglicher Gedanke, die API von Netflix zu verwenden, denn dieser Streaming-Dienst ist bekannt dafür, dass er eine hohe Menge an Daten erfasst und auch sehr viel mit diesen arbeitet. Es hat sich aber herausgestellt, dass diese API nicht öffentlich zugänglich ist. Infolgedessen haben wir uns ein wenig umorientiert und die allgemeinere API von „The Movie Database“ verwendet. Zudem wollten wir den Corona-Aspekt nicht vernachlässigen und haben auch hier mit einer weiteren API eine Möglichkeit gefunden, zumindest die elementaren Kennzahlen der Pandemie in unser Dashboard einbinden zu können. Somit war die Grundlage unserer Gruppenarbeit geschaffen.


<a name="OidG"/>

### Organisation innerhalb der Gruppe
Für die Organisation innerhalb der Gruppe mussten als erstes Kommunikationswege geschaffen werden. Dies wurde vor allem bei „Teamsitzungen“ durch Discord und Microsoft Teams realisiert. Absprachen für Arbeiten außerhalb der regulären Vorlesungszeit wurden über WhatsApp gehalten, meist wurden hier aber nur Termine gesucht, um sich gemeinsam in einer der anderen beiden Plattformen auszutauschen und weiterzuarbeiten. Discord wurde nach einiger Zeit durch Teams ersetzt, da hier die Möglichkeit besteht, die Steuerung beim Teilen des Bildschirms anzufordern und auch hier die Qualität der Kommunikation höher war.

Eine direkte Rollen- bzw. Aufgabenverteilung wurde nie direkt im Team beschlossen, jedoch muss man an dieser Stelle erwähnen, dass Timo sich nahezu alleine um die Erfassung und Aufbereitung der Daten und die Datenbank gekümmert hat, ohne ihn wäre das Projekt also definitiv anders verlaufen. Durch die von Timo geschaffene Basis an Daten konnte die Gruppe dann zusammen am Design des Dashboards arbeiten. Ursprünglich sollten hier die Aufgaben auf die einzelnen Teammitglieder mit Hilfe der Reiter verteilt werden, es hat sich aber rausgestellt, dass Ergebnisse wesentlich schneller in Teamarbeit erzielt werden. Das hat zum einen mit der gegenseitigen Aushilfe bezüglich Kreativität und technischer Umsetzung zu tun, zum anderen aber auch mit dem geringeren Abstimmungsaufwand im Team. Diese Vorgehensweise hatte den Vorteil, dass es ein sehr transparentes Bild innerhalb der Gruppe über den Status des Projekts gab und jeder die Möglichkeit hatte, seine Ideen auf mehr als nur einem Reiter zu verwirklichen.

Trotz einer nicht vorhandenen Rollenverteilung gab es dennoch einen „Mural-Verantwortlichen“ innerhalb der Gruppe, welcher den Status des Projekts nach jeder Arbeit dokumentieren sollte. Mural war ein gutes Tool, um die ersten Ideen zusammenzufassen, jedoch wurde relativ schnell zur Wiki-Funktion von GIT gewechselt, da es beim Projekttagebuch lediglich notwendig war, den aktuellen Stand stichpunktartig festzuhalten und Mural hierfür schlichtweg zu umfangreich ist. So hat sich GIT als zentrales Tool für das Team etabliert, wo nicht nur Dateien, sondern auch andere Dinge ausgetauscht werden konnten.


<a name="Datenquellen"/>

## Datenquellen
<a name="Covid"/>

### Covid-Zahlen
Die Corona-Zahlen für Deutschland (kommulierte Fälle, Genesene und Totdesfälle) wurden von der Open-API [https://covid19-germany.appspot.com/](https://covid19-germany.appspot.com/) bezogen. Unter der URL [https://covid19-germany.appspot.com/now](https://covid19-germany.appspot.com/now) hat diese API ein JSON-Objekt ausgeliefert, welches die für diese Anwendung relevanten Zahlen enthielt:
```json
{
  "current_totals": {
    "cases": 3689424,
    "deaths": 89140,
    "recovered": 3486603,
    "tested": "unknown"
  },
  ...
}
```
Diese API ist mittlerweile leider nicht mehr verfügbar. Als Alternative kann nun das Programm DBHandler.exe im out-Verzeichnis verwendet werden:   
`DBHandler --covid week=25 cases=1234567 deaths=9876 recovered=654321`
<a name="TMDb"/>

### Film- und Serien-Trends
Die Daten im Bezug auf die Trends der Film- und Serienbranche werden von *TheMovieDatabase (TMDb)* gezogen. Diese Datenbank ist über einen API-Key zugänglich, welchen sich jeder Account-Inhaber erstellen lassen kann. Über eine REST-Schnittstelle kann dann der gewünschte Datensatz aus der durchaus umfangreichen Datenbasis abgerufen werden. Ein entsprechender HTTPS-Request für die beliebtesten 20 Filme der Woche sieht dann wie folgt aus:

`https://api.themoviedb.org/3/movie/popular?api_key=<API-KEY>`

Die Response enthält dann ein JSON-Objekt folgender Art:
```json
{
 "page": 1,
 "results":[
  {
   "backdrop_path": "/wwFBRyekDcKXJwP0mImRJjAnudL.jpg",
   "genre_ids":[27],
   "id": 632357,
   "original_language": "en",
   "overview": "Alice, a young hearing-impaired girl...",
   "popularity": 6600.217,
   "poster_path": "/6wxfWZxQcuv2QgxIQKj0eYTdKTv.jpg",
   "release_date": "2021-03-31",
   "title": "The Unholy",
   "vote_average": 7.1,
   "vote_count": 668,
   ...
  },
  ...
 ]
}
```
Da dieses Objekt-Array noch nicht alle relevanten Informationen enthält, müssen die genaueren Informationen zu den Filmen und den zugehörigen Datensätzen (z.B. Besetzung, Produktionsländer, ...) noch einzeln abgerufen werden. Dazu kann wieder die REST-Schnittstelle der API verwendet werden:

Genauere Infos zu einem Film: `https://api.themoviedb.org/3/movie/11?api_key=<API-KEY>`  
Credits für einen Film: `https://api.themoviedb.org/3/movie/11/credits?api_key=<API-KEY>`  
Genauere Infos zu einer Person: `https://api.themoviedb.org/3/person/54693?api_key=<API-KEY>`  
... 

Analog dazu können die Daten zu den Serien-Trends und den beliebten Personen abgerufen werden:  

Serien-Trends: `https://api.themoviedb.org/3/trending/series/week?api_key=<API-KEY>`  
Beliebte Personen: `https://api.themoviedb.org/3/trending/person/week?api_key=<API-KEY>`
<a name="Datenbank"/>

### Datenbank
Die APIs liefern immer nur die aktuellen Zahlen und Werte. Deshalb musste über den Projektzeitraum eine Datenbank aufgebaut werden, aus welcher die Daten ins PowerBI-Dashboard geladen werden können. Aus dem einfachen Grund, dass alle Projektmitglieder in der Berufsschule schon Erfahrungen damit gesammelt haben, wurde sich für eine MySQL-Datenbank entschieden. Die entworfene und verwendete Datenbank entspricht folgendem ERD:
![](https://github.com/TimoSto/MovieRatings/blob/main/database/erd4.png)

Die Datenbank kann lokal aufgesetzt werden, indem die Skripte `database/STARTUP_DB.sql` und `database/CREATE_DB.sql` z.B. im Kontext einer MySQL-Workbench ausgeführt werden.

<a name="Programm"/>

### Transformation der Daten
Die Überführung der Daten der APIs in die Datenbank erfolgt über das Programm `SaveTrendsOfWeek.exe` im out-Verzeichnis. Dieses Programm wurde in Golang entwickelt, der Quellcode ist im Ordner `SaveTrendsToDB` zu finden. Die Prozesse lassen sich folgendermaßen beschrieben:
1. Verbindung zur Datenbank herstellen (Die Zugangsinformationen werden aus der `config.json` ausgelesen)
2. Covid-Zahlen von API laden
3. Covid-Tabelle in Datenbank erweitern oder den bestehenden Datensatz aktualisieren
4. Film-Trends von API laden
5. Genauere Informationen zu den Filmen und den beteildigten Personen abrufen
6. Tabellen ergänzen oder aktualisieren (z.B. Movies, Genre, Country, Personen)
7. Zwischen-Tabellen ergänzen oder aktualisieren (z.B. Movie-Genre, Movie-Credits)
8. Movie-Trends-Tabelle ergänzen oder aktualisieren
9. Serien-Trends von API laden
10. Genauere Informationen zu den Serien und den beteildigten Personen abrufen
11. Tabellen ergänzen oder aktualisieren (z.B. Series, Genre, Country, Personen)
12. Zwischen-Tabellen ergänzen oder aktualisieren (z.B. Series-Genre, Series-Credits)
13. Series-Trends-Tabelle ergänzen oder aktualisieren
14. Personen-Trends von API laden
15. Personen-Tabelle ergänzen
16. Personen-Trends-Tabelle ergänzen
17. Datenbank-Verbindung schließen

Die Daten aus der API können komfortabel über den Standard-JSON-Parser von Golang ausgelesen werden. Eine resultierende Daten-Struktur ist z.B. folgende:
```go
package apiClient

type Movie struct {
	ID                   int       `json:id`
	Title                string    `json:title`
	Overview             string    `json:overview`
	Popularity           float64   `json:popularity`
	Revenue              float64   `json:revenue`
	Poster_Path          string    `json:poster_path`
	Release_Date         string    `json:release_date`
	Vote_Average         float64   `json:vote_average`
	Vote_Count           float64   `json:vote_count`
	Genres               []Genre   `json:genres`
	Runtime              int       `json:runtime`
	Tagline              string    `json:tagline`
	Production_countries []Country `json:production_countires`
	Cast                 []PersonJob
	Crew                 []PersonJob
	WatchProviders       ProviderResultSetDE
}
```
Die Typen `Genre`, `Country`, `PersonJob` und `ProviderResultSetDE` sind dabei ähnlich aufgebaute eigens definierte Strukturen. Die Attribute `Cast`, `Crew`und `WatchProviders` haben keinen JSON-Bezeichner, da diese nicht direkt aus dem API-Movie-Objekt kommen, sondern aus separaten API-Requests, und dann im Nachhinein befüllt werden.  

Die Funktion, um genauere Informationen zu einem Film abzurufen, sieht dann wie folgt aus:  
```go
func(client *APIClient)GetMovieByID(id int) Movie {
	resp, err := http.Get(fmt.Sprintf("https://api.themoviedb.org/3/movie/%v?api_key=%v", id, client.APIKey))
	if err != nil {
		panic(err)
	}
	res, err := ioutil.ReadAll(resp.Body)
	if err != nil {
		panic(err)
	}
	var movie Movie
	err = json.Unmarshal(res, &movie)
	if err != nil {
		panic(err)
	}
	movie.Title = strings.Replace(movie.Title, "'","\\'", -1)
	movie.Overview = strings.Replace(movie.Overview, "'","\\'", -1)
	movie.Tagline = strings.Replace(movie.Tagline, "'","\\'", -1)
	credits := client.GetCreditsForMovie(movie.ID)
	if len(credits.Crew) > 8 {
		movie.Crew = credits.Crew[:8]
	} else {
		movie.Crew = credits.Crew
	}
	if len(credits.Cast) > 8 {
		movie.Cast = credits.Cast[:8]
	} else {
		movie.Cast = credits.Cast
	}
	providers := client.GetStreamingProvidersForMovie(movie.ID)
	movie.WatchProviders = providers
	return movie
}
```
Abgesehen vom einfachen Lesen der JSON-Response von der API werden in den String-Attributen die einfachen Anführungszeichen durch ein `\\'` ersetzt, damit es später nicht zu Konflikten mit den Anführungszeichen in den SQL-Befehlen kommt. Cast, Crew und Provider werden wie oben schon erwähnt über separate Funktionen gefüllt. Bei dem Cast und der Crew wird sich jeweils auf die ersten acht Personen beschränkt, da der Datenbestand sonst viel zu groß werden würde.

Für die Interaktion mit einer MySQL-Datenbank benötigt Golang spezielle Datentypen, welche einen nicht vorhandenen Wert (NULL-Wert) händeln können. Deshalb müssen separate MySQL-Strukturen definiert werden:
```go
package sqlClient

type Movie struct {
	ID          int             `json:id`
	Title       sql.NullString  `json:title`
	Overview    sql.NullString  `json:overview`
	Popularity  sql.NullFloat64 `json:popularity`
	Revenue     sql.NullString  `json:revenue`
	PosterPath  sql.NullString  `json:posterPath`
	ReleaseDate sql.NullString  `json:release_date`
	VoteAVG     sql.NullFloat64 `json:voteAvg`
	VoteCount   sql.NullInt64   `json:VoteCount`
	Runtime     sql.NullInt64   `json:runtime`
	Tagline     sql.NullString  `json:tagline`
}
```
Die `id` ist ein normaler Integer, da dieser Wert der Primärschlüssel der Movies-Tabelle ist und dementsprechend nicht NULL sein kann.  

In Golang können die Daten von der API-Struktur leicht in die MySQL-Strukturen überführt werden. Für den Fall, dass jemand an den Prozessen genauer interessiert ist, wurde der Quellcode in `saveTrendsToDB` an den wichtigen Stellen mit beschreibenden Kommentaren versehen.  

Die Funktion, welche ein Movie-Objekt der API in MySQL speichert, sieht folgendermaßen aus:
```go
func(client *SQLClient)CreateMovieEntry(movie apiClient.Movie) {
	//Eintrag für Film in SQL-DB hinzufügen
	fmt.Println("Create MovieEntry "+movie.Title)
	sqlstr := fmt.Sprintf("INSERT INTO Movies(id, title, overview, popularity, releaseDate, posterPath, voteCount, voteAvg, revenue, runtime, tagline) VALUES(%v,'%v','%v',%v,'%v','%v',%v, %v,'%v', %v, '%v')",movie.ID, movie.Title, movie.Overview, movie.Popularity, movie.Release_Date, movie.Poster_Path, movie.Vote_Count, movie.Vote_Average, movie.Revenue, movie.Runtime, movie.Tagline)
	_, err := client.Exec(sqlstr)
	if err != nil {
		panic(err)
	}
	for _,genre := range movie.Genres {

		client.CreateMovieGenreEntry(movie.ID, genre.ID)
	}
	for _,country := range movie.Production_countries {

		client.CreateMovieCountryEntry(movie.ID, country.ISO_3166_1)
	}
	for i,person := range movie.Cast {
		if i > 5 {
			break
		}
		client.CreateMoviePersonEntry(movie.ID, person.ID, "Actor_"+person.Character)
	}
	for i,person := range movie.Crew {
		if i > 5 {
			break
		}

		client.CreateMoviePersonEntry(movie.ID, person.ID, person.Job)
	}
	for _,provider := range movie.WatchProviders.Buy {

		client.CreateMovieProviderEntry(movie.ID, provider.Provider_id, "buy")
	}
	for _,provider := range movie.WatchProviders.Rent {

		client.CreateMovieProviderEntry(movie.ID, provider.Provider_id, "rent")
	}
	for _,provider := range movie.WatchProviders.Flatrate {

		client.CreateMovieProviderEntry(movie.ID, provider.Provider_id, "flat")
	}
}
```
In den Funktionen `CreateMovieGenreEntry(movieId int, genreId int)` usw. wird natürlich zunächst überprüft, ob es den zugehörigen Eintrag in der `Genres`-Tabelle schon gibt und dieser wird dann ggf. ergänzt. Diese Funktion wird auch nur aufgerufen, wenn es die angegebene `movieId` noch nicht gibt. Ansonsten wird die Funktion `ÙpdateMovieEntry(movie apiClient.Movie, sqlmovie Movie)` aufgerufen.  

Dieses Programm aktualisiert natürlich nur die Datenbank, die auf dem ausführenden Rechner läuft. Um trotzdem für alle Projektmitglieder einen gleichen Stand sicherzustellen, loggt `SaveTrendsOfWeek.exe` alle SQL-Befehle, welche es gegen die Datenbank ausführt, in der Daten `database/FILLDB.sql`. Das bedeutet, wenn man die Datenbank neu aufsetzt und dieses Skript ausführt, hat man wieder denselben Datenbestand, wie zuvor.  

Damit hat sich über den Projektverlauf aber ein Problem ergeben: Die Datenbank ist sehr schnell gewachsen und die `FILLDB.sql` beinhaltet viele redundante Befehlsaufrufe (INSERT und in den folgenden Wochen kamen viele UPDATES). Die Datei hatte schon um die 15.000 Zeilen und diese alle auszuführen hat sehr viel Zeit in Anspruch genommen. Deshalb wurde ein weiteres Programm in Golang geschieben, welches dieses Problem zumindest verringert. Über die Kommandozeile im out-Verzeichnis kann über den Befehl `DBHandler.exe --convert` der aktuelle Datenbank-Zustand in eine saubere SQL-Datei überführt werden (nur INSERTS). Diese Datei (`database/rebuild.sql`) hat zum aktuellen Zeitpunkt nur etwa halb so viele Befehlsaufrufe, wie `FillDB.sql`.  

Was dabei passiert, ist eigentlich nur, dass sämtliche Spalten aus den Tabellen nach und nach ins Programm geladen und von diesem in SQL-INSERT-Statements überführt werden. Dabei musste natürlich darauf geachtet werden, dass die referenzielle Integrität nicht verletzt wird (z.B.: MovieGenre-Tabelle kann nicht vor der Movies-Tabelle gefüllt werden). Dieses Programm wird seit dem Ausfall der Covid-API auch für die Hinterlegung der Covid-Zahlen verwendet (s.o.).

Die Zugangsdaten zur MySQL-Datenbank bzw. dem MySQL-Server können in der `config.json` konfiguriert werden.
<a name="Build"/>

### Bauen der Anwendungen
Für das Bauen der Anwendungen benötigt man eine installierte Golang-Version (am besten v1.16). Alternativ kann auch die `build.bat` verwendet werden, um die beiden Programme zu kompilieren. Was diese macht, ist im Prinzip ganz einfach:
1. Baut ein (Linux-)Docker-Image, in welchem bereits die gebauten EXE-Dateien liegen
2. Startet einen dummy-Container aus diesem Image
3. Kopiert die Dateien aus dem Container auf die lokale Festplatte (ins out-Verzeichnis)
4. Stoppt und löscht den dummy-Container  

Dies ist aber nur relevant, sobald Änderungen an dem Quellcode in `SaveTrendsToDB` vorgenommen wurden.

<a name="DashboardDaten"/>

## Überführung der Daten in ein Dashboard
Für das Dashboards zur Visualisierung all dieser Daten wurde/wird PowerBI verwendet. Dies unterstützt nativ eine MySQL-Datenbank als Datenquelle. Aufgrund der Komplexität der Datenbank und der vielen verschiedenen Zusammenhänge der Datensätze wurde nicht einfach die gesamte Datenbank ins PowerBI geladen, sondern es wurden spezielle Abfragen für jedes Visual ausgearbeitet, deren Ergebnistabellen dann in der .pbix-Datei gespeichert wurden. Die Abfrage für die Geschlechterverteilung beim beliebtesten Film der jeweiligen Woche sieht z.B. folgendermaßen aus:
```sql
select mwp.weekNr, mwp.popularity, m.title, p.gender, count(*), 
case p.gender
when 1 then 'weiblich'
when 2 then 'männlich'
when 3 then 'divers'
when 0 then 'unbekannt'
end as geschlecht
from movieweekpopularity as mwp
inner join movies as m on m.id=mwp.movieId
inner join moviecredits as mc on mc.movieId=mwp.movieId
inner join personen as p on p.id = mc.personId
where mwp.popularity = (select mwp2.popularity from movieweekpopularity as mwp2
where mwp2.weekNr = mwp.weekNr
order by mwp2.popularity desc limit 0,1)
group by weekNr, p.gender
order by weekNr, p.gender
```
Das erstellte Dashboard soll immer nur die Daten zu der Woche anzeigen, die in der Sidebar ausgewählt ist. Die Auswahl-Liste in der Sidebar wird über eine Abfrage, nennen wir sie mal `covid`, befüllt. Damit die anderen Diagramme und Visuals auch nur die Daten mit dieser Wochennummer anzeigen, muss zum einen ein globaler Filter für die aktuell ausgewählte Kalenderwoche angelegt werden. Zum anderen muss man PowerBI auch mitteilen, dass das weekNr-Attribut der jeweiligen Abfrage mit den weekNr-Attribut der `covid`-Abfrage korrespondiert. Das kann man relativ einfach über die "Modell"-Ansicht in PowerBI erreichen.
<a name="Design"/>

## Design-Entscheidungen
Beim Design des Dashboards wurde sich in gewissem Maße an gängigen Standards der Webentwicklung orientiert, auch wenn diese natürlich nicht 1:1 auf PowerBI übertragen werden können. Die persistente Tab-Bar sowie die Sidebar geben einen guten Überblick darüber, wo man sich gerade befindet und welche Information die angezeigten Daten enthalten.  
