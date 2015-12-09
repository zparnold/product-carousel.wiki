# How-to Setup this plugin

* Download the repository src or dist directory.
* Add the following lines to the `<head>` of your HTML document
* * `<link rel="stylesheet" href="product-carousel.css">`
* * `<link rel="stylesheet" href="product-carousel-theme.css">`
* * `<script type="text/javascript" src="product-carousel.js"></script>`

Add any `<div>` to your HTML page and add the class `"product-carousel"` to it like so:
* `<div class="product-carousel">`

Finally in the footer of your HTML document before the `</body>` tag, insert the following line:
    <script>
        $(".product-carousel").productCarousel()
    </script>

Or
    <script>
        $(".product-carousel").productCarousel(opts)
    </script>

Where `opts` is a JSON object containing options specified in the documentation on the next page.