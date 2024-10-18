# Animations (kvikun?)

Hægt er að animate-a gröfin með því að kalla á ```animate``` fallið. Fallið tekur inn tvær stillingar, ```type``` og ```duration```. ```type``` segir til um tegund á animation og ```duration``` lengd hennar í sekúndum.

```javascript
chart.animate({ type: 'left-to-right', duration: 1 });
```

Hér fyrir neðan er dæmi um animation á línuriti þar sem ```animate``` fallið er notað. Þegar smellt er á grafið ætti það að animate-a. Athugið að ef animations virðast ekki virka gæti verið að "prefers-reduced-motion" sé stillt á "reduce".

```javascript
let linurit = new LineChart(
	'linurit-animated',
	{'f': Array.from(Array(11).keys()).map((i) => [i, i])}
);

linurit.canvas.onclick = (e) => {
	linurit.animate({'duration': 1});
};
```

Stundum vill maður ekki að grafið birtist fyrr en það er kallað á ```animate``` eða ```draw``` föllin en þá er hægt að stilla

```javascript
animated: true
```

í smiðnum. Einnig er hægt að búa til ný animation með því að kalla nokkrum sinnum á ```draw``` fallið og uppfæra gögnin með einhverju millibili.
