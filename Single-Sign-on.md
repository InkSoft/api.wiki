Implementing single sign-on with the design studio is fairly simple.  When you create a user account in your system, you should also create an InkSoft user account using the CreateUser API call.  This will give you a user ID which you can pass in to the design studio parameters.  When UserID is specified, all art is saved to that user account, and all the art in the "My Saved Art" area is pulled from that user's account identifier.

You will typically need to add a column or lookup table to remember which InkSoft user ID goes with which of your users.

For more details on the inputs and outputs of the CreateUser API, please consult the documentation in your admin portal.