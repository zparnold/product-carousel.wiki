# How-to Setup this plugin

* Download the repository src or dist directory.
* Add the following lines to the `<head>` of your HTML document
* * `<link rel="stylesheet" href="horizontal.css">`
* * `<script type="text/javascript" src="pc.js"></script>`
* * `<script type="text/javascript" src="pcwrapper.js"></script>`

Add any `<div>` to your HTML page and add the class `"product-carousel"` to it like so:
* `<div class="product-carousel">`

Finally in the footer of your HTML document before the `</body>` tag, insert the following line:
```
<script>
    $(".product-carousel").PCWrapper()
</script>
```
Or:
```
<script>
    $(".product-carousel").PCWrapper(opts)
</script>
```
Where `opts` is a JSON object containing options specified in the documentation on the next page.