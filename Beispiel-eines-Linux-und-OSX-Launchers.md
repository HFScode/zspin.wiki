Sie nutzen also OSX oder Linux und haben somit keinen Launcher?
Kein Problem. Verwenden Sie dieses Skript:
```bash
#!/bin/bash

if [ "$1" == "mame" ]; then
  echo "launching mame with game $2";
  cd /directory/containing/mame;
  ./mame64 $2;

elif [ "$1" == "genesis" ]; then
  echo "launching gens with game $2";
  cd /directory/containing/gens;
  ./gens $2;

# elif
#   etc...

else
  echo "system not supported ($1) (game: $2)";
fi
```
Konfigurieren Sie das script nach Ihren Bedürfnissen und speichern Sie esals `launcher. sh` ab.    
Vergessen Sie nicht die Berechtigungen an der Datei mit `chmod +x Launcher. sh` richtig zu setzen.

Verwenden Sie für die zspin config die folgenden Werte:


| Parameter       | value                                                |
| --------------- | ---------------------------------------------------- |
| Launcher binary | `/bin/bash`                                          |
| Launcher params | `/directory/containing/launcher.sh {system} {rom}`   |