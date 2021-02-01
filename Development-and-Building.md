## Development
CIView will run without a build in modern browsers but only through a local sever . Download the code and then create an HTML file like the one  below, which imports the CSS and non modular JS files. All imported paths will be relative to where your html file is placed. You can then import any JS modules or create new ones. Just point your browser to localhost/path/to/file.html in order to run it.

#### Example Development File
```
<!DOCTYPE HTML>
<html>
	<head>
  		<meta http-equiv="Content-Type" content="text/html; charset=iso-8859-1">
 		<link rel="stylesheet" type="text/css" href="../css/jquery-ui-bootstrap/jquery-ui-1.10.3.custom.css">
		<link rel="stylesheet" type="text/css" href="../css/slickgrid/slick.grid.css">
		<link rel="stylesheet" type="text/css" href="../css/slickgrid/slick.default.theme.css">
		<link rel="stylesheet" type="text/css" href="../css/fa-5.5.0/all.css">
		<link rel="stylesheet" type="text/css" href="../css/dc.min.css">
		<link rel="stylesheet" type="text/css" href="../css/gridstack.css">
		<link rel="stylesheet" type="text/css" href="../css/ciview.css">
	</head>
	<body>
		<div id ="fp1" style="display:inline-block;height:400px;width:49%;border:1px solid black;"></div>
		<div id ="fp2" style="display:inline-block;height:400px;width:49%;border:1px solid black;"></div>

		<script src="../src/vendor/jquery.min.js"></script>
		<script src="../src/vendor/jquery-ui.min.js"></script>
		<script src="../src/vendor/jquery-ui-fixes.js"></script>
        
		<script type="module">
		    //import any modules here (raltive location)
		    import {FilterPanel} from "../src/graphs.js"
		    //code here
		</script>
	</body>
</html>
```

## Building
For production, all CSS and JS files are compresses and concatenated using webpack.
```
webpack --config ciview_config.js
```
The ciview_config.js is found in the root folder. The *babel-loader* rule can be omitted if you don't want CIView to run on older browsers and the publicPath under the *file-loader* rule can be altered if you want the images loaded from a different folder. For example you may want to specify an absolute location, then you can have CIView on different pages refencing the same folder. In this case on your server, just place the images folder from the output of the build in whatever location you specified in publicPath.

The index file (src/indexes/ciview.js) simply imports modules and attaches them to the window object. If you don't want to pollute the global environment, you can write your code in the index file instead.

If you already have jquery or fontawesome on your page, you can omit these from the build by removing the plugins option from  ciview_config.js and removing the fontawesome import from the index file (src/indexes/ciview.js)

