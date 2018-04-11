Dans le but de donner un peu de visuel à la page `Factory`, nous avons décider de changer la couleur des bières en fonction de leur quantité de malt. Plus une bière aura de Malt plus elle sera sombre.

Cette fonctionnalité a été implémentée par l'ajout d'un filtre (`templatetags`) `beerColor` qui s'utilise dans le template de la manières suivante : 
```django
<div style="background-color:hsl(36, 100%, {{ beer.need_malt|beerColor }}%);" /></div>
```