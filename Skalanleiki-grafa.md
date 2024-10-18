# Skalanleiki grafa
Til eru nokkrar stillingar sem segja til um stærð hlutana á grafinu. Tvær þeirra hafa að gera með skalanleika.

## ```dynamicFontSize```
Stillingin ```dynamicFontSize``` segir til um hvort að leturstærð grafsins eigi að skalast skv. vídd canvas nóðunar. Þegar leturstærðin er reiknuð er miðað við stillingarnar ```dynamicFontSizeCenter``` og ```fontSize```.

```
stærð = fontSize * (vídd / dynamicFontSizeCenter)
```

Þegar víddin er jöfn ```dynamicFontSizeCenter``` er stærðin jöfn ```fontSize```.

Sjálfkrafa eru stikarnir:

```javascript
dynamicFontSize = true
dynamicFontSizeCenter = 400
fontSize = 10
```

## ```resizeListener```

Stillingin ```resizeListener``` er ekki kveikt sjálfkrafa en hægt er að kveikja á henni með

```javascript
resizeListener: true
```

Þegar hún er kveikt þá er hlustað eftir því hvort að lögun gluggans breytist og grafið teiknað aftur miðað við ný hlutföll og stærðir þegar það gerist.
