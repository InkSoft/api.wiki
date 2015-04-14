There are three main API calls to use when creating a custom product catalog screen:

1.  GetProductCategoryList - This call returns all categories and subcategories in a given store, including their names and links to all of their cover art.  Use it to provide category-based navigation for your product catalog.  

2.  GetProductList - this call returns all products in a given category or matching a search term.  When a user clicks a category or searches the catalog, you will typically call this to get matching products and show thumbnails and a brief description of each.

3.  GetProduct - this call returns detailed information about a single product.  You can use it when a user selects a product returned from GetProductList to display colors, long description, preview images of each side, and more.

If you are integrating your custom product catalog with the design studio, simply pass in the selected product and color IDs to the design studio's parameters after a user chooses to customize a particular product, and the design studio will start up with that product already selected.