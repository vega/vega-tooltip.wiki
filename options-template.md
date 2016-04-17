Here's a template for `options`, which user pass in through the APIs

```js
var options = 
{
    showAllFields: true | false | undefined, // true by default, undefined equals true
    fields: [
      {
         field: 'field1', // user provides, vlSpec supplements when showAllFields is true or undefined
         title: ...,              	// user provides, vlSpec supplements
         formatType: ..., 			// user provides, vlSpec supplements
         format: string-specifier,	// user provides, vlSpec supplements

         aggregate: 'min', 			// user provides, vlSpec supplements
         timeUnit: 'yearmonth'      // vlSpec supplements
         bin: true | false   		// vlSpec supplements
      },
      ...
    }],
    
    colorTheme: 'light' | 'dark'
};
```
Here's how the tooltip works, at a high level:
```js
// vlSpec supplements options
if (Vega-Lite) {
	if (options.showAllFields === false) {
		vlSpec supplements existing fields in options.fields;
	}
	else {
		vlSpec supplements all fields;
	}
}

// prepare data for tooltip
if (options.showAllFields === false) {
	go through options.fields, format accordingly;
}
else {
	go through item.datum, format according to options.fields;
}

// bind data to tooltip
// render tooltip
// update tooltip as mouse moves
```