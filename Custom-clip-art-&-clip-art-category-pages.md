There are two main API calls to use when creating a custom clip art selection screen:

1.  GetArtCategoryList - This call returns clip art categories in a given store, including their names and links to all of their cover art.  Use it to provide category-based navigation for your clip art catalog.  Note that unlike the product category API call, GetArtCategoryList returns only a single level of categories, so when a user selects a category, you should call it again with that category's ID to retrieve all subcategories.

2.  GetArtList - this call returns all clip art in a given category, all clip art for a given user, or matching a search term.  When a user clicks a category, chooses to browse "My Saved Art", or searches the catalog, you will typically call this to get matching clip art and show thumbnails and a brief description of each.

When a user chooses to customize or use a piece of clip art, simply pass the clip art's art_id value to the design studio's ArtID parameter, and the design studio will start up with that clip art already selected and on the product.