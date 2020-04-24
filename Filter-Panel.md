
## Creating a Panel

A filter panel is created with the `new FilterPanel(div,data,config)`

* div - the id of div element or a jquery element
* data - is a list of objects containing key value pairs. It is a good idea for each object to have a key 'id' with a unique value. However if this is not the case, a random id will be assigned to the object.
* config - an object containing various settings (optional)
    * menu_bar - if true, a menubar is added with the buttons add graph and reset all
    * graphs - a list of graph/chart configs that will be added to the panel, see [Adding a Graph](#Adding-a-Graph)
    * columns - a list of column configs containing field,name and datatype, see [Specify Columns](#Specifying-Columns) 
      These columns will be available to the user to create and colour graphs by.

## Adding a Graph

The types of charts available are:

* **Scatter Plot** wgl_scatter_plot - used for  numerical (double or integer) fields displaying points on x,y axis.
* **Bar Chart** bar_chart - more strictly speaking a histogram, for displaying the frequency of numeric field, which is shown in a number of equal size bins (vertical bars).
* **Ring Chart** ring_chart - a pie chart for showing categorical (text) data.
* **Row Chart**  row_char -a chart with horizontal rows each showing the number of data items in each category of a text field. The total of a numerical field can also be shown , but a box plot (showing average and ranges) is probably more relevant to display data this way.
* **Box Plot** box_plot - shows the average and quartile ranges of the specified (numeric) field for the specified categories in a text field
* **Time Chart** time_line_chart - shows the number of items in each time interval. As with the row chart, it can also show the sum of another (numerical) field at each interval.
* **Bar Chart (Column Average)** average_bar_chart - shows the average value for each specified field. To ensure differing values can fit on the same scale, the average is scaled between the median +/- 1.5*IQR (the same as the whiskers on a boxplot).

    

A graph can be added with `addChart(config)` or a list of configs can be given to the constructor when creating the filter panel (see  [here](#Creating-a-Panel)). The bare minimum needed for each chart config is:-

* chart_type - bar_chart,row_chart,ring_chart or wgl_scatter_plot
* param - the field (or fields) that the graph will display 

This method will return the id of the chart, which can be supplied in the config otherwise a random one will be assigned.

The chart can be removed with `removeChart(id)` which returns true if the chart was successfully removed.

## Specifying Columns

Use the `setColumns()` method giving a list of columns objects, each object describing the field e.g.
```
[
    {field:"height",name:"Height",datatype:"double"},
    {field:"type",name:"Type",datatype:"text"}
]  
```
These are the columns that will be available to the user to add new graphs or colour existing ones.



## Getting Information from the Panel ##
 `addListener(func,id)` will add a listener to the panel that will be called every time a filter is applied. The callback receives an object containing the id of the data item to the item itself and the the number of items. For example the following code will print the id of all remaining items when a filter is applied:-
```
addListener(function(items,length){
     for (let id in items){
         console.log(id);
     }
});
```
To get the currently applied filters use the `getFilters()` method which returns a list of filter objects that describe each filter with field, value and operand keys e.g.
```
[
    {field:"color",operand:"=",value:"["blue","red"]},
    {field:"height",operand:"between",value:[1.1,1.6]
]
```
To get information on all graphs  present in the panel, use `getGraphs()` which returns a list of all graph configs. This can be stored and used to re-create the panel at a later date e.g.
```
let graphs = JSON.stringify(fp.getGraphs());
//store the variable
fp = new FilterPanel("div-a",{graphs:JSON.parse(graphs)});

```

## Missing Data
Each chart can cope with missing data - in the case of charts showing categorical data an extra category none will be added . For numerical charts, the items lacking a value in the specified field(s) will be excluded from the chart

## Chart Configs
### Attributes applicable to all charts
* **chart_type** Either bar_chart,wgl_scatter_plot,ring_chart,row_chart -compulsory
* **param** The field to be displayed in the chart. For some charts displaying multiple fields a list of fields is required
* **id** The id of the chart - optional. If no id is supplied, a random id will be given and returned in the *addChart()* method
* **title** The title of the chart - optional. If not supplied, the chart will be have the same title as the supplied param
* **location** The filter panel is based on 12 columns and an unlimited amount of rows. Although The location specifies where to place the graph, some auto-arrangement will take place to achieve a compact layout.By default, any graph added will be placed in the top left hand corner with width of 4 and height of 3.
    * x the column in which to place the graph
    * y the row in which to place the graph
    * width the width in columns of the graph
    * height the height in rows of the graph
    
* **color_by** Applicable to Bar Charts, Scatter Plots and Time Charts. An object with the following structure
    * scheme the name of the color scheme or a list of css colours. Optional - if missing a default scheme will be used
    * column describes the field with which to colour the graph
        * field the name of the field (the key in the data)
        * name the label of the field
        * datatype the datatype of field (text,integer,double or date)
        * min_value any item containing a value less then this value will be capped (only applicable to integer/double fields-optional)
        * max_value any item containing a value greater then this value will be capped (only applicable to integer/double fields-optional)
        log
        * log_scale  if true a log scale will be applied to the colour (only applicable to integer/double fields-optional)

### Bar Graph (Histogram) - bar_chart

* **display_max**  a number which specifies the maximum value to display - all values greater than this will be aggregated in the final bar of the histogram - the default value is the greatest value in the data.

* **display_min**  a number which specifies the minimum value to display - all values smaller than this will be aggregated in the first bar of the histogram - the default value is the smallest value in the data.

* **bin_number** the number of bars to display - default is 10

* **max_y** the y axis normally expands or contracts to accommodate the data. If the max_y value is set the y axis is fixed at this value

### Bar Chart (Column Average) - average_bar_chart

* **param** a list of fields of which the scaled average will be shown

* **labels** The labels for each bar (in the same order as given in param)

### Scatter Plot - wgl_scatter_plot

* **param** a list containing the x and y field
* **radius** the radius of point
* **axis**
    * x_label  the x axis label (default is the field name)
    * y_label  the y axis label (default is the field name)
    * x_log_scale  if true x scale will be log10 (default false)
    * y_log_scale  if true y scale will be log10 (default false)

Note that log scales can cope with 0 and negative values. A negative value is just represented as the -log10 of the absolute value. Numbers between -1 and 1 are represented as 0, so this scale is no good if the majority of values are between these values 

* **on_filter** How this graph shows filtered data, with a value of 'hide' filtered data points are hidden whereas 'opaque' will fade filtered data points. The default is hide

* **brush** The brush available to the user to select data points, by default this is 'default' which is a re-sizeable/movable rectangle. 'poly' allows the user to draw a freehand shape around the selection

When the plot is initially displayed (or when it is centred) the graph will contain all the points - however a default region can be specified using the min/max config parameters. If any are missing they default to the largest/smallest data point. The user can still zoom in/out but the default display will be specified by these parameters

* **max_x**  the maximum x value to initially display
* **max_y**  the maximum y value to initially display
* **min_x**  the minimum x value to initially display
* **min_y**  the minimum y value to initially display

### Ring(Pie) Char - ring_chart

* **cap** - Only the top x categories will be displayed in the chart,  remaining ones will be lumped into the 'other' segment. The default is 8

### Row Chart - row_char

* **param** Normally each bar shows the number of items and a single text field is used. But if you want the sum of another (numeric) variable, use a list containing a text field and a numeric field respectively.
* **cap**   Only the top x categories will be displayed in the chart,  remaining ones will be lumped into the 'other' bar. The default is 8
* **delimiter** If the field contains multiple values separated by a character, then this delimiter needs to be specified (usually a comma or semicolon) . By default no splitting of the data is carried out so a,b would be displayed as literally a,b

### Box Plot - box_plot

* **param**  a list of two fields, the first being a text field describing the categories and the second a numeric field containing the values to display. If more than two fields are on the list than the box plot will show all values in the field 
* **cap** The maximum number of categories to display, the rest will be lumped together as other.
* **show_points** if true shows all the data points on the plot - not recommended for large datasets
* **show_outliers**  if true shows (only) the outliers
* **use_columns** if true than the fields given in param will be used in the chart (instead of the categories in the first field). This will automatically be true if more than 3 fields were specified in param
* **colors** only applicable if the plot is showing columns - each box will be the colour of the given (the colours should be in the same order as the fields given in param)
* **labels**  only applicable if the plot is showing columns -  each box will be the labelled by the given label (the labels should be in the same order as the order of the fields given in param)


### Time Chart - time_line_chart
* **param**  Normally the number of items is shown at each time interval, but you can show the sum of another parameter by giving a list specifying the time field and numeric field respectively
* **intervals**  the time intervals to display year,month,week or day - default is month
* **max_y**  The y axis normally expands or contracts to accommodate the data. If the max_y value is set the y axis is fixed at this value


If you want to display only data within a certain period use display_max and display_min. Unlike with the histogram any data lying outside this region will be ignored. Any date format recognised by JavaScript's Date object can be used.

* **display_max**  the maximum date to display (default -the most recent date in the data)
* **display_min**  the minimum date to display (default- the oldest date in the data)

