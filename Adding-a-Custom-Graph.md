To add a chart type you must create a class which extends MLVChart. For a full working example see [example3](https://martinsergeant.github.io/ciview/examples/example3.html)

## Initialising the Chart

The constructor needs to pass the ndx, div and config variables to the super constructor, where they will become attributes.

* ndx- the [crossfilter](https://github.com/crossfilter/crossfilter/wiki/API-Reference) object 
* div (jquery element) - the div that houses the chart
* config -  the config object describing the chart

Note that the config is copied so if you want to alter the config in the constructor, use *this.config* instead of *config*. A string which identifies the chart type needs to be assigned to the *type* variable. This is the tag that will be used in the config when adding the chart to the Filter Panel  The chart needs to be registered by adding an object to the static MLVChart member *chart_types* using the type as a key. At the bare minimum, this object needs to describe the name and class of the chart type. See [example2](https://martinsergeant.github.io/ciview/examples/example2.html) and below for a trivial example which just displays text in the chart:-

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


## Updating the Chart
You will probably want the chart to display some aspect of the data and update the data when a filter is applied. Depending on what data you want to display, you may want to create a dimension and group from the [crossfilter](https://github.com/crossfilter/crossfilter/wiki/API-Reference) object (ndx). If you are planning to allow users to filter data using the chart, then you will definitely need to create a dimension in order to filter the crossfilter object as this behaves as the data view

To respond to external filtering, override the *_hide* method.  This method supplies the 'ids' parameters which is an object containing the remaining ids (after filtering) as keys pointing to each individual data item. You also have access to crossfilter object to query the data view e.g. *this.ndx.allFiltered()*, which will return a list of all currently filtered items.
```
constructor(ndx,div,config){
    .......
    this.dim=ndx.dimension((d)=>{
        return d[config.param];
    });
    this.group =  this.dim.group().reduceCount();
    .......
}

_hide(ids,length){
    let grps = this.group.all();
    //update chart

}
```

To update the chart when it is resized , you need to override the setSize(x,y) method , you need to call the super method and then use height and width (both are integers specify pixels), which takes into consideration the height of the title.

```
setSize(x,y){
    super.setSize();
    //scale chart depending on this.height and this.width

}
```

## Coloring the Chart
If you want the user to color the chart by a field in the data then you need to add a *getColorOptions* method, which returns an object specifying what type of field the chart can be colored by (number, text or all) and the id of the element to attach the color legend to.
```
getColorOptions(){
     return {
         datatype:"number",
         div:this.div.attr("my-holder-id")
     }
}
```

In the constructor you need to call the setColorFromConfig method which will process the color_by directive in the config and then call colorByField

```
....
if (this.config.color_by){
    this.setColorFromConfig();
}
....
```

The colorByField method is where the actual coloring takes place, it accepts one argument , an object containing information about which field to color by, the colo scale etc.:-

* column
    * field- the field name
    * name - the field label
    * datatype - the datatype of the field
* func - the color function which accepts a value and returns a 
* scheme - the color scheme used
in the case of text fields
* value_to_color - the values as keys and 
* value_to_number - for each value, the number of items with that value(in the unfiltered data) 

in most cases only the func and column.field is required
```
colorByField(obj){
    let data = this.ndx.allFiltered();
    let field= obj.column.field;
    for (let item of data){
        let color = obj.func(item[field]);
        //color the item
        ..........
    }

}
```

## Filtering the Chart
To filter the chart you need the user to interact with chart and call a filter method. This method will never be called externally but by a user interacting with the chart, so you need to add a handler to the chart which calls the filter method. The method needs to apply the filter to its dimension as well as updating its view and and broadcast the filtered results (see below)
```
constructor(ndx,div.config){
     ....
     //Add a handler for the filtering
     this.text_div.click((e)=>{
        this.setFilter($(event.target).text().trim());
     });
     //clear the filter when the reset button is pressed
     this.reset_but.click((e)=>{
         this.setFilter(null);
     });
    ....
}


setFilter(value){
    if (value == null){
        this.reset_but.css("visibility","hidden");
        this.dim.filter(null);
    }
    else{
        this.dim.filter((d)->{
             return d===value;
        });
        this.reset_but.css("visibility","hidden");
    }
    //code here to update the view e.g. fade values that are not filtered
    
    //redraw all dc charts
    dc.redrawAll();
    //redraw all non-dc charts(except this one)
    this.updateListener(this.dim.getIds(),this.config.id);
}
```

The *removeFilter* method is called by the container when all filters are to be removed from container. In this case no broadcasting will take place,
as the container will do this at the end when all charts have had their filters removed

```
removeFilter(){
    if (this.dim.hasCurrentFilter()){
         this.dim.filter(null);
    }                     	
}
````

## Cleaning Up
In the *remove* method, you need to clean up any resources held by the chart. All filters on the crossfilter need to be cleared, and information about the remaining items needs to be returned 


```
remove(){
    let left = null;
    if (this.dim.hasCurrentFilter()){
         this.dim.filter(null);
         left = this.dim.getIds(); 
    }
    this.dim.dispose();

    //do any more cleaning up
    return left;
}
```

