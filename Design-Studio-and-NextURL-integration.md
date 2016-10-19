#Design studio integration with NextURL

Some InkSoft customers may have a more complex custom e-commerce and order fulfillment system where they want to utilize the design studio only for the art and design features, but want to handle all the quoting and size entry themselves.  This kind of integration is less common but it is very flexible.

The first integration point is the design studio parameter "NextURL".  Using NextURL, you can tell the design studio to forward to a URL of your choosing immediately after the user saves their design.  The design studio will look for the string "designID=0" in NextURL and at runtime it will be replaced with the correct design ID so your page can extract it from the query string.

The next integration point is the GetDesignSummary API call (http://stores.inksoft.com/GetDesignSummary/{{YourStoreID}}/{{Design ID}}).  This call allows you to get the images and metadata for the design the user saved.

NextURL is also a great way to offer a "Edit this design" feature, where you may be on a page that displays the user's selected products and designs and they would like to change something.  You can open up the design studio with all the information you'll need to track the user in cookies or in NextURL, then when the user is done saving you will be passed a new design ID for your own internal processing.

Some customers who decide to forego using the InkSoft cart also have their own order fulfillment software and do not want to enter orders into the InkSoft back end.  These customers can get the high-resolution rendered art from one of our rendering API calls, and handle everything else on their own system.

Other customers may want to offer the customized checkout experience but still use InkSoft's admin portal for downloading the art and managing the order fulfillment side of things.  These customers will need to implement all the cart methods described in the [CartURL integration method](https://github.com/InkSoft/api/wiki/Design-Studio-and-external-cart-integration), but will also need to add functionality to add each item to the cart using the /Cart/Add/ API endpoint.  For more details on how to add/remove/update cart items, please refer to the API documentation in the admin portal, or turn on checkout from designer in your store and you can see how the designer implements all the cart adding and updating.