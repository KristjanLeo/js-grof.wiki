Fyrirfram eru skilgreindir nokkrir fastar í ```CHART_CONSTANTS```. Þessa fasta er hægt að stilla og eiga þeir þá við öll gröfin sem teiknuð eru á síðunni eftir að þeim er breytt. T.d. ef breytt væri

```javascript
CHART_CONSTANTS.FONT_SIZE = 12;
```

Myndi það láta leturstærðina vera sjálfkrafa 12 fyrir öll gröf sem búin eru til með smiðunum eftir breytinguna. Hins vegar er hægt að eiga ennþá við stakt graf með því að nota stillinguna ```fontSize```.

```javascript
fontSize: 8
```

Hér fyrir neðan eru allir þeir fastar sem hægt er að stilla:

| 	Fasti   	|	Tegund  	|		Áhrif			|
|:----------------------|:----------------------|:--------------------------------------|
|BG_COLOR|String|Hex strengur með sex tölustöfum sem segir til um bakgrunn grafana. Sjálfkrafa er gildið '#222222'.|
|STROKE_COLOR|String|Hex strengur með sex tölustöfum sem segir til um línu liti grafana. Sjálfkrafa er gildið '#FFFFFF'.|
|DATA_COLORS|Array|Fylki af hex strengjum með sex tölustöfum sem segja til um liti á gagnahópum grafana.|
|CHART_PADDING_LEFT, CHART_PADDING_RIGHT, CHART_PADDING_TOP, CHART_PADDING_BOTTOM|Number|Gildi milli 0 og 1 sem segja til um hve mikið pláss verður utan við grafið á tiltekinni hlið. Sjálfkrafa er gildið 0,1.|
|FONT_SIZE|Number|Gildi sem segir til um leturstærð grafana þegar breidd þeirra er jöfn dynamicFontSizeCenter ef kveikt er á dynamicFontSize, annars föst leturstærð þeirra. Sjálfkrafa 10.|
|DYNAMIC_FONTSIZE_CENTER|Number|Hver á breidd grafsins að vera þegar leturstærðin er fontSize. Sjálfkrafa 400.|
|RESOLUTION_UPSCALE|Number|Stiki sem segir til um hve mikið á að margfalda upplausn grafsins (í öðru veldi). Alls ekki hafa þennan stika of háan. Sjálfkrafa 2.|
|TITLE_SIZE|Number|Margfaldast við leturstærðina til að mynda nýja leturstærð fyrir titil grafsins. Sjálfkrafa 2,5.|
|LINE_WIDTH|Number|Þykkt lína grafsins. Sjálfkrafa 1.|
|FLOAT_FORMAT|String|Hvernig á að hafa formið á fleytitölum. Möguleikar eru ```','```(, fyrir framan aukastafina) ```',.'```((. fyrir framan aukastafina og , í þúsundaskiptingum)) ```'.,'```(, fyrir framan aukastafina og . í þúsundaskiptingum) og ```'.'```(. fyrir framan aukastafina). Sjálfkrafa er gildið ```'.'```|
