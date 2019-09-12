A filter panel is created with the `new FilterPanel(div,data,config)`

* div
* data is a list of objects containing key value pairs
* config
    * menu_bar - if true a menubar is added with the buttons add graph and reset all
    * graphs - a list of graph/chart configs that will be added to the panel

A graph can be added with addChart(config)


### Chart Configs
#### Attributes applicable to all charts
* **chart_type** Either bar_chart,wgl_scatter_plot,ring_chart,row_chart -compulsory
* **param** The field to be displayed in the chart. For scatter plots an array containing the x and y fields respectively
* **id** The id of the chart - optional. If no id is supplied, a random id will be given and returned in the *addChart()* method
* **title** The title of the chart - optional. If not supplied, the chart will be have the same title as the supplied param
* **location** The filter panel is based on 12 columns and an unlimited amount of rows. Although The location specifies where to place the graph, some auto-arrangement will take place to achieve a compact layout.By default, any graph added will be placed in the top left hand corner with width of 4 and height of 3.
    * x -the column in which to place the graph
    * y - the row in which to place the graph
    * width - the width in columns of the graph
    * height - the height in rows of the graph
    
* **color_by** Applicable to bar charts and scatter plots. An object with the following structure
    * scheme - the name of the color scheme or a list of css colours. Optional - if missing a default scheme will be used
    * column - describes the field with which to color the 
        * field -  the name of the field (the key in the data)
        * name - the label of the field
        * datatype - the datatype of field (text,integer,double or date)
        * min_value - any item containing a value less then this value will be capped (only applicable to integer/double fields)
        * max_value - any item containing a value greater then this value will be capped (only applicable to integer/double fields)
        log
        * log_scale - if true a log scale will be applied to the colour (only applicable to integer/double fields)

#### Bar Graph (Histogram) - bar_chart

* **display_max** - A number which specifies the maximum value to display - all values greater than this will be aggregated in the final bar of the histogram - the default value is the greatest value in the data.

* **display_min** - A number which specifies the minimum value to display - all values smaller than this will be aggregated in the first bar of the histogram - the default value is the smallest value in the data.

* **bin_size** The number of bars to display - default is 10

* **max_y** The y axis normally expands or contracts to accommodate the data. If the max_y value is set the y axis is fixed at this value

