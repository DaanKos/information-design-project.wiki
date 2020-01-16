Nog niet bekend met het concept? Check dan eerst de concept pagina.

## Week 1:

In de eerste week ben ik begonnen met het verwerkelijken van ons concept in een werkend prototype met echte data.
Hiervoor heb ik in het begin vooral testdata gebruikt, dit zijn een paar rijen uit de dataset, in dit geval alle zorginstellingen uit Amsterdam in 2018.

Ik ben begonnen met de opbouw van de pagina en welke structuur daarbij het handigst is. Hierbij heb ik, na het een en ander te proberen, gekozen voor de volgende opbouw:

```html
<div>
  <div class="planeetDiv">
    <div class="textDiv">
      <p>"Naam zorginstelling"</p>
      <p>Winstpercentage: "Winstpercentage zorginstelling"%</p>
    </div>
    <div>
      <svg width="Math.sqrt(("Winstpercentage zorginstelling")/(Math.PI)))*45" height="<- zelfde formule als width">
        <circle cx="Math.sqrt(("Winstpercentage zorginstelling")/(Math.PI)))*22.5" cy="<- zelfde formule als cx" r="<- zelfde formule als cx" style="fill: url(#"Gradient die past bij type zorg van zorginstelling");">
        </circle>
      </svg>
    </div>
  </div>
</div>
```



Na styling toe te passen op de verschillende elementen, kom ik dan op dit soort planeten uit:

![Voorbeeld planeten](https://i.imgur.com/NGakebR.png)

## Week 2:
Aan het begin van week 2 hebben we de laatste feedback op ons concept gekregen vanuit pointer, en op de vrijdag van week 1 hebben we ook nog wat feedback gekregen.

Verder heb ik in de tweede week heb ik veel geworsteld met het omzetten van de echte dataset, wat een csv file is, naar iets waar ik gemakkelijk mee aan de slag kan in de uitwerking. Zoals op de concept pagina staat beschreven is er een filter functie (alleen entries uit een bepaalde stad visualiseren) 