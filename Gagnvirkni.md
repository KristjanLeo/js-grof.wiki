Með því að nota eftirfarandi stillingu er hægt að búa til gröf sem eru gagnvirk.

```javascript
interactive: true
```

Hlustað er eftir ```mousemove``` atburðum á canvas nóðunni og brugðist við á mismunandi hátt eftir því hver tegund grafsins er (sjá hér fyrir neðan).

# Línurit

Þegar fært er bendilinn yfir línuritin sjást (x, y) gildin á þeim punkti sem er næstur bendlinum í x-stefnu í hverju falli. Þegar stikinn ```interactive``` er ```true``` þá er mikilvægt að taka einnig fram stikana ```interactivityPrecisionX``` og ```interactivityPrecisionY``` en þeir segja til um fjölda aukastafa í hvorri vídd þegar birt er gildi punktana á grafinu. Hér er dæmi um graf sem er gagnvirkt:

```javascript
let linurit = new LineChart(
	'linurit-interactive',
	{
		'sin(x)': Array.from(Array(101).keys()).map((i) => [i/100 * 2, Math.sin(i*Math.PI*2/100)]),
		'cos(x)': Array.from(Array(101).keys()).map((i) => [i/100 * 2, Math.cos(i*Math.PI*2/100)])
	},
	{
		interactive: true,
		interactivityPrecisionX: 2,
		interactivityPrecisionY: 4,
		resizeListener: true,
		points: false,
		areaUnder: true,
		tickSuffixX: ' pi'
	}
);
```

# Skífurit

Þegar fært er bendilinn yfir skífuritin stækkar viðeigandi partur skífunar og hlutfall hans af heildinni birtist. Athugið að þetta mun aðeins virka ef ekki er þegar verið að sýna prósentuna. Þegar stikinn ```interactive``` er ```true``` þá er mikilvægt að taka einnig fram stikann ```interactivityPercentagePrecision``` en hann segir til um fjölda aukastafa þegar hlutfallið er birt. Hér er dæmi um graf sem er gagnvirkt:

```javascript
let skifuritInteractive = new PieChart(
	'skifurit-interactive',
	{
		'Blár': 10,
		'Hvítur': 10,
		'Grár': 30
	},
	{
		interactive: true,
		interactivityPercentagePrecision: 0,
		fontSize: 17,
		legend: true,
		dataColors: [
			'#77AAFF',
			'#FFFFFF',
			'#777777'
		],
		resizeListener: true
	}
);
```

# Súlu og stöplarit

Þegar fært er bendilinn yfir súlurnar birtist gildi tilheyrandi súlu/hóps. Athugið að þetta mun aðeins virka ef ekki er þegar verið að sýna gildið. Hér er dæmi um graf sem er gagnvirkt:

```javascript
let suluritInteractive = new BarChart(
	'sulurit-interactive',
	{
		'Blár': 10,
		'Hvítur': 10,
		'Grár': 30
	},
	{
		interactive: true,
		dataColors: [
			'#77AAFF',
			'#FFFFFF',
			'#777777'
		],
		resizeListener: true,
		min: 0
	}
);
```