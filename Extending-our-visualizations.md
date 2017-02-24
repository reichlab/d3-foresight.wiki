Currently we have a pattern to extend our visualizations which follows a close match to the [decorator pattern](https://en.wikipedia.org/wiki/Decorator_pattern). Pseudo code example:
```Javascript
class Timechart
  constructor () {
    this.legend = new Legend(this)
  }
  ... later on ...
  plot () {
    this.legend.plot()
  }
```
Changing to more closely follow the pattern would only require delegating creating the legend object to the user and having an uniform interface for both the Timechart and it's decorators.
```Javascript
class Legend
  contructor (timechartInstance) {
    this.timechart = timechartInstance
  }
  plot () {
    ... extension code goes here ...
    this.timechart.plot()
    .. or here ...
  }
```
By doing this we can have users decide if they want a legend or not, by instantiating the decorators they want.
`new Legend(new Timechart())` or simply `new Timechart()`.

Note that the only requirement is to have the same interface, in the case we had one or more parameters, all decorators would have them too.
