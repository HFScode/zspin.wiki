La position des wheels est définie par un fichier nommé wheel.json placé dans le dossier database du système voulu.

Il se présente sous cette forme:

> wheel.json  


```json
{
  "transitionTime": 400,
  "selectPosition": 2,
  "hide": false,
  "hideStart": 1500,
  "hideDuration": 1500,
  "type": "horizontal",
  "points": [
    {"x":35, "y":80, "transform": "rotate(-70deg)", "scale":1, "index":1},
    {"x":40, "y":80, "transform": "rotate(-70deg)", "scale":1, "index":2},
    {"x":60, "y":80, "transform": "rotate(0deg)",   "scale":2, "index":3},
    {"x":80, "y":80, "transform": "rotate(-70deg)", "scale":1, "index":2},
    {"x":85, "y":80, "transform": "rotate(-70deg)", "scale":1, "index":1},
  ]
}
```

Vous pouvez vous aider de [JSON Lint](http://jsonlint.com/) pour valider votre fichier.    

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
 3. ***type***: permet de choisir le sens de rotation des elements (peut etre `horizontal` ou `vertical`).

 

 1. ***points***: permet de placer su votre
        écran les points constituant votre wheel.

 

 - *x*: placement sur l'axe
       horizontal en pourcentage.
 - *y*: placement sur l'axe vertical en
       pourcentage.
 - *angle*: rotation de l’élément.
 - *transform*: transformations de l'element (voir [Transformations CSS](http://www.w3schools.com/css/css3_3dtransforms.asp)).
 - *index*: numérotation de l’élément. Attention
       selectPosition+1

Ce qui donne dans notre exemple:

![](http://img15.hostingpics.net/pics/140712json.png)