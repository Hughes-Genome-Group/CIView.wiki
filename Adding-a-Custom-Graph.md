Graphs based on dc charts are easy to add, must extend MLVChart, a very simple example which 

constructor needs to pass the ndx, div and and config to the super constructor
The  chart will have the following attributes
* ndx- the crossfilter object
* div (jquery element) - the div to put the chart
* config
* title_span holds the title
```
class NewChart extends MLVChart{
    constructor(ndx,div,config,columns){
        super(ndx,div,config);
        this.div.text(this.config.text);
        
        

    }



}
MLVChart.chart_types["new_chart"]={
    "class":TextBoxChart

}

```



