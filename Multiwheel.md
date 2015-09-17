

Hyperspin ne permettait pas de pointer un database type "main menu" depuis un autre du même format. Zspin rectifie cela et vous pouvez maintenant classer vos systèmes sur plusieurs niveaux.
Le seul impératif reste que le menu initial soit nommé *Main Menu.xml*.

**Exemple:** 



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

En sélectionnant *Arcade* nous ouvrons le database *Arcade.xml*


----------


> Arcade.xml

```xml
<menu>
  <game name="Capcom"/>
  <game name="Cave"/>
  <game name="SNK Neo Geo"/>
</menu>
```


En sélectionnant [i]Capcom[/i] nous ouvrons le database [i]Capcom.xml[/i]


----------


> Capcom.xml[

```xml
<menu>
  <game name="Capcom Play System"/>
  <game name="Capcom Play System 2"/>
  <game name="Capcom Play System 3"/>
</menu>
```

Puis pour finir en sélectionnant [i]Capcom Play System[/i] nous ouvrons le database [i]Capcom Play System.xml[/i]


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
		<synopsis>Troisième épisode de la célèbre série des 19XX. Tout au long des six niveaux de ce jeu, on va se battre contre des avions, chars, des bateaux. On traverse des contrées assez variées comme la campagne, la mer et même une ville.</synopsis>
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
		<synopsis>Cadillacs & Dinosaurs  met en scène un monde étrange où le futur et le passé ne font qu'un : le jeu se situe en 2513, et les hommes vivent en harmonie avec les dinosaures.</synopsis>
		<enabled>yes</enabled>
</game>....
</menu>
```


Le seul impératif est de créer un dossier [i]Media[/i] au nom de votre .xml et contenant les médias nécessaires à l'affichage du menu comme suit:

![](http://img11.hostingpics.net/pics/650754multi.png)