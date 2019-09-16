An Image Table can be created using `new ImageTable(div,data_view,config)`

* **div** - either the div id or the jquery element to hold the table
* **data_view** - the dataview containing the data
* **config** can have the following
    * url_field - the fielf in the data that contains the url link to the image to be displayed for that data row
    * url_base - if url_field is not specified then a url base should be give. This assumes images have the url
    <url_base><id><suffix>. For example http://mysite/images/image. The default suffix is .png
    * image_suffix - if url base is specified this is used for the image suffix (default .png)
    * initial_image_width - sets the initial width of each image (default is the image's natural width)
