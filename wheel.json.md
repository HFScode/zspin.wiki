La position des wheels est définie par un fichier nommé wheel.json placé dans le dossier database du système voulu.

Il se présente sous cette forme:


'''> {   "transitionTime": 170,   "selectPosition": 14,   "hide": false,  
> "hideStart": 1500,   "hideDuration": 1500,   "points": [
>     {"x":-25, "y":80, "angle":-70, "scale":1, "index":1},
>     {"x":-20, "y":80, "angle":-70, "scale":1, "index":2},
>     {"x":-15, "y":80, "angle":-70, "scale":1, "index":3},
>     {"x":-10, "y":80, "angle":-70, "scale":1, "index":4},
>     {"x":-5, "y":80, "angle":-70, "scale":1, "index":5},
>     {"x":0, "y":80, "angle":-70, "scale":1, "index":6},
>     {"x":5, "y":80, "angle":-70, "scale":1, "index":7},
>     {"x":10, "y":80, "angle":-70, "scale":1, "index":8},
>     {"x":15, "y":80, "angle":-70, "scale":1, "index":9},
>     {"x":20, "y":80, "angle":-70, "scale":1, "index":10},
>     {"x":25, "y":80, "angle":-70, "scale":1, "index":11},
>     {"x":30, "y":80, "angle":-70, "scale":1, "index":12},
>     {"x":35, "y":80, "angle":-70, "scale":1, "index":13},
>     {"x":40, "y":80, "angle":-70, "scale":1, "index":14},
>     {"x":60, "y":80, "angle":0, "scale":2.2, "index":15},
>     {"x":80, "y":80, "angle":-70, "scale":1, "index":14},
>     {"x":85, "y":80, "angle":-70, "scale":1, "index":13},
>     {"x":90, "y":80, "angle":-70, "scale":1, "index":12},
>     {"x":95, "y":80, "angle":-70, "scale":1, "index":11},
>     {"x":100, "y":80, "angle":-70, "scale":1, "index":10},
>     {"x":105, "y":80, "angle":-70, "scale":1, "index":9},
>     {"x":110, "y":80, "angle":-70, "scale":1, "index":8},
>     {"x":115, "y":80, "angle":-70, "scale":1, "index":7}   ] }'''


Vous pouvez donc agir sur: 

 

 

 1. ***transitionTime***: Le temps de transition pour le passage d'une wheel à
        l'autre.
 2. ***selectPosition***: désigne la wheel active, sachant que la
        numérotation commence de 0. Donc dans notre exemple la wheel 14 est
        désigné par la position de l'index 15

 

 1. ***hide***: true/false, désigne si
        vous souhaitez activer le hide ou pas.

 

 1. ***hideStart***: désigne à partir de
        combien de temps le hide va débuter.
 2. ***hideDuration***: désigne la durée
        pour que les wheels disparaissent.

 

 1. ***points***: permet de placer su votre
        écran les points constituant votre wheel.

 

 - *x*: placement sur l'axe
       horizontal en pourcentage.
 - *y*: placement sur l'axe vertical en
       pourcentage.
 - *angle*: rotation de l’élément.
 - *scale*: zoom sur
       l’élément.
 - *index*: numérotation de l’élément. Attention
       selectPosition+1

Ce qui donne dans notre exemple:

![](http://img15.hostingpics.net/pics/140712json.png)