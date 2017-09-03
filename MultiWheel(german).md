Hyperspin erlaubt verweise des gleichen Types, wie zum Beispiel das "Hauptmenü" innerhalb seiner Datenbanken nicht.  Zspin korrigiert dieses Problem. Mit Zspin können Ihre Systeme jetzt auf merheren Ebenen organisiert werden. Der einzige Imperativ besteht darin, dass das Ausgangsmenü den Namen Main "Menu.xml" trägt.

**Beispiel:** 



----------


> Main Menu.xml

```xml
<menu>
  <game name="Arcade"/>
  <game name="Consoles"/>
  <game name="Consoles Portables"/>
  <game name="Ordinateurs"/>
</menu>
```
Durch den Aufruf von _Arcade_, wird auf die _Arcade.xml_ Datenbank vewiesen.


----------


> Arcade.xml

```xml
<menu>
  <game name="Capcom"/>
  <game name="Cave"/>
  <game name="SNK Neo Geo"/>
</menu>
```


Durch den Aufruf von _Capcom_, wird auf die _Capcom.xml_ Datenbank vewiesen.

----------


> Capcom.xml[

```xml
<menu>
  <game name="Capcom Play System"/>
  <game name="Capcom Play System 2"/>
  <game name="Capcom Play System 3"/>
</menu>
```

Anschließend verweisen wir durch den Aufruf _Capcom Play System_, auf die Datenbank _Capcom Play System.xml_

----------


> Capcom Play System.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<menu>
	<header>
		<listname>Capcom Play System</listname>
		<lastlistupdate>17/09/2015</lastlistupdate>
		<listversion>Capcom Play System v.17/09/2015</listversion>
		<exporterversion>HyperFreeDb Version v1.0 Copyrights (c) 2015 Bopz44</exporterversion>
	</header>
<game name="1941" index="True" image="">
		<description>1941 : Counter Attack</description>
		<cloneof>...</cloneof>
		<crc>ED615B22</crc>
		<systems>Capcom Play System</systems>
		<manufacturer>Capcom</manufacturer>
		<developer>Capcom</developer>
		<year>1990</year>
		<genre>Shoot them up</genre>
		<rating>CERO - C</rating>
		<score>14</score>
		<players>2 joueurs</players>
		<language>JAP</language>
		<synopsis>Dritte Folge der berühmten 19XX-Serie. Während der sechs Levels dieses Spiels werden wir gegen Flugzeuge, Panzer und Boote kämpfen. Wir durchqueren sehr abwechslungsreiche Regionen wie Land, Meer und sogar eine Stadt.</synopsis>
		<enabled>yes</enabled>
</game>
<game name="dino" index="True" image="">
		<description>Cadillacs and Dinosaurs</description>
		<cloneof>...</cloneof>
		<crc>75CAC250</crc>
		<systems>Capcom Play System</systems>
		<manufacturer>Capcom</manufacturer>
		<developer>Capcom</developer>
		<year>1993</year>
		<genre>Beat them all</genre>
		<rating>ESRB - E</rating>
		<score>16</score>
		<players>2 joueurs</players>
		<language>USA</language>
		<synopsis>Cadillacs & Dinosaurs inszenieren eine seltsame Welt, in der Zukunft und Vergangenheit eins sind: das Spiel spielt 2513, und die Menschen leben in Harmonie mit Dinosauriern..</synopsis>
		<enabled>yes</enabled>
</game>....
</menu>
```


Die einzige Voraussetzung ist, dass Sie einen _Media_ Ordner im Namen Ihrer. xml-Datei erstellen, der die Medien enthält, die zum Anzeigen des Menüs benötigt werden:


![](http://img11.hostingpics.net/pics/650754multi.png)