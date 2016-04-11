Here's a template for `options`, which user pass in through the APIs

```js
var options = 
{
	/* visible to users */
	fields: ['field1', 'field2', 'field3'],
	fieldConfigs: // (1) user provides, (2) vlSpec supplements
	{	
		'field1': 
		{ 
			title: 'title1',
			formatType: 'number' | 'time' | undefined, // if undefined, we don't use the provided format. instead, we do datalib auto format 
			format: string-specifier // remove timeUnit
		}
	}
	colorTheme: 'light' | 'dark',

	/* not visible to users */
	bin: ['field1', 'field2'] // vlSpec supplements this
};
```