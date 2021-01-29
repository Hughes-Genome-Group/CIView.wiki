To add a chart type you must create a class which extends MLVChart. 

## Initialising the Chart

The constructor needs to pass the ndx, div and config variables to the super constructor, where they will become attributes.

* ndx- the [crossfilter](https://github.com/crossfilter/crossfilter/wiki/API-Reference) object 
* div (jquery element) - the div that houses the chart
* config -  the config object describing the chart

Note that the config is copied so if you want to alter the config in the constrictor. use *this.config* instead of config. A string which identifies the chart type needs to be assigned to *type* variable. This is the tag that will be used in the config when adding the chart to the Filter Panel  The chart needs to be registered by adding an object to the static MLVChart member *chart_types* using the type as a key. At the bare minimum, this object needs to describe the name and class of the chart type. See below for a trivial example which just displays text in the chart:-

```
class TextBoxChart extends MLVChart{
    constructor(ndx,div,config){
        super(ndx,div,config);
        this.type="simple_text_box";
        //add a div with text specified in the config
        this.text_div= $("<div>").text(this.config.text).appendTo(this.div);  
    }
}

//register the chart
MLVChart.chart_types["simple_text_box"]={
    "class":TextBoxChart,
    "name":"Text Box"
}

//add it to a filter panel
f_panel.addChart({type:"simple_text_box",text:"Some text......"});

```

Depending on what data you want to display you may want to create a dimension and group from the [crossfilter](https://github.com/crossfilter/crossfilter/wiki/API-Reference) object (ndx). If you are planning to allow users to filter data using the chart, then you will definitely need to create a dimension in order or filter the crossfilter object. For example 

## Updating the Chart
You will probably want the chart to
You will probably want the chart to display some data and update the data when a filter is supplied, to  to do this, you can use  ndx.allFiltered() which will return a list of all currently filtered items. The *_hide* method is called which is an object with id a keys and the items as objects.
and length the number of filtered items. You can create a dimension with crossfilter, which you will need to do if you want the user to interactively filter using the chart

```
this.dim = this.ndx.dimension(function(f){
         d
}

