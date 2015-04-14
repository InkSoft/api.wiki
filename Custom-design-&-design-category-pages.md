There are three main API calls to use when creating a custom design template screen:

1.  GetStoreDesignCategoryList - This call returns design categories in a given store, including their names and links to all of their cover art.  Use it to provide category-based navigation for your design template catalog.  Note that unlike the product category API call, GetStoreDesignCategoryList returns only a single level of categories, so when a user selects a category, you should call it again with that category's ID to retrieve all subcategories.

2.  GetStoreDesignList - this call returns all designs in a given category or matching a search term.  When a user clicks a category or searches the catalog, you will typically call this to get matching designs and show thumbnails and a brief description of each.

3.  GetUserDesignList - If you have the InkSoft UserID for the current user, you can show them their saved designs by calling this API call with their UserID.  You can treat the returned designs just like you do store designs returned from GetStoreDesignList.

When a user chooses to edit a design, simply pass the design's ID to the design studio's DesignID parameter, and the design studio will start up with that design already selected and on the product.