An Image Table can be created using `new ImageTable(div,data_view,config)`

* **div** - either the div id or the jquery element to hold the table
* **data_view** - the dataview containing the data
* **config** can have the following
    * url_field - the field in the data that contains the url link to the image to be displayed for that data row
    * url_base - if url_field is not specified then a url base should be given. This assumes that all images have the following location url_base~id~suffix. For example given a url_base  of http://mysite/images/image, the  table would look for an image whose data id was 23 at http://mysite/images/image23.png.  The default suffix is .png, although this can be changed
    * image_suffix - if url base is specified this is used for the image suffix (default .png)
    * initial_image_width - sets the initial (preferred) width of each image (default is the image's natural width). The actual width of the image will be altered such images in each row take up all the width of the container.
    * show_info_box - if true when an image is clicked an information box will be shown showing the values of any fields that have been  set - see [Setting the Fields](#Setting-the-Fields)
    * margin - the margin of each image in the table (default 10px)
    * background_color - the background color of the table - default is light gray


## DataView

The table requires a dataview which is created from a list of objects containing key/value pairs of the data. There are two types of dataview available, the basic MLVDataView and FilterPanelDataView, which syncs the table with the graphs in a [Filter Panel](Filter-Panel)

Creating an image table with just data:-
```
data={image:"some_url",field1:"value1,field2:"value2.....},...};
let dv = new MLVDataView(data);
let it = new MLVImageTable("table-div,dv,{url_field:"image"});
```

Creating an Image table linked to filter panel
```
data={image:"some_url",field1:"value1,field2:"value2.....},...};
let fp = new FilterPanel("filter-div",data);
let dv = new FilterPanelDataView(fp);
let it = new MLVImageTable("table-div,dv,{url_field:"image"});
```
## Setting the Fields
In order to show columns and provide choices for users to sort and filter, information about fields (columns) in the data set needs to given using the method `setColumns(columns)` where columns is a list of  column objects with the following format:-

* field - the name of the field
* name - the human readable label for the field
* datatype - either text,integer,double or date
* sortable - if true than the user can sort on this column (default false)
* filterable - if true than the user can filter on this column (default false)


## Sorting Data

### Progmatically

Data is sorted using the the dataview `data_view.sortData(sort_columns)`, with the sort_columns being a list of the columns objects (in order to be sorted) . E.g to sort a list of items by country and then height the following list would be used:- 
```
[
{
   sortAsc:True,
   sortCol:{datatype:"text",field:"country"}
},
{
   sortAsc:True,
   sortCol:{datatype:"integer",field:"height"}
}
]
```
You also need to update the view and store the columns which were sorted (in order to keep the user informed)
```
im_table.show()
im_table.sort_columns= sort_columns
```
**N.B.** A convenience method is `im_table.sortTable(sort_cols)` which will do all of the above for you
### Allowing the User to Sort

Simpy use the image table's `showSortDailog()` method.

## Filtering Data

Filtering is carried out on 
setFilterInfo(field,operand,value)

* field - the field to filter
* operand
    * for text data, one of:-   =, !=, contains, not_contains
    * for numeric data one of:-   =, !=, >,  <, between
* value 
    * for text data , a string
    * for numeric data a number or if the operand was between an array of two numbers

data_view.filterData()

The table will automatically be updated

### Allowing the User to Filter

Simply use the table's `showFilterDialog()` method.


## Listeners
To add a listener use `addListener(type,func,id)` . The id is optional, if one is not supplied a random id will be generated and returned by the method. To remove a listener use `removeListener(id)`. The types of listeners are:


**image_clicked,image_over and image_out**  - These listeners pass the original jquery event, the item (a dictionary of key value/fields) associated with the image and the image itself (as a jquery element)
```
filter_panel.addListener("image_clicked",function(e,item,img){
        console.log(e.shiftKey);
        console.log(item.name);
        console.log(image.attr("src"))
    },"my_click_handler");
```











