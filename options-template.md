Here's a template for `options`, which user pass in through the APIs

```js
var options = 
{
    showAllFields: true | false | undefined, // true by default, undefined equals true
    customFields: [
      {
         field: 'field1', // user provides (vlSpec supplements when showAllFields === true || undefined)
         title: ...,              	// user provides, vlSpec supplements
         formatType: ..., 			// user provides, vlSpec supplements
         format: string-specifier,	// user provides, vlSpec supplements

         aggregate: 'min', 			// vlSpec supplements
         timeUnit: 'yearmonth'      // vlSpec supplements
         bin: true | false   		// vlSpec supplements
      },
      ...
    }],
    
    colorTheme: 'light' | 'dark'
};
```