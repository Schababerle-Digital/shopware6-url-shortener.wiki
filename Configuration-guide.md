Sie suchen die [deutsche Version](https://github.com/Schababerle-Digital/shopware6-url-shortener/wiki/Konfigurationsanleitung)?
***

# URL Shortener

Welcome to the configuration guideline for the schababerle.digital Advanced URL Shortener.

# Installation

You can use the standard way of installing plugins into your Shopware 6 store. For more information visit the official [Shopware 6 Documentation](https://docs.shopware.com/en/shopware-6-en/extensions/myextensions).

# Usage

The process of creating a short url is pretty straight forward. After the installation you'll find the url shortener plugin in the "Content" section of your store admin backend.

## View all short links

When visiting the above mentioned link you'll find the list view of all your current short links. The list contains both paused and active short links. Click on the short id or use the context menu at the end of each row to access the details of a short link. If you want to create a new short link, just use the blue button at the top ("Add").

## Create a short link

In the list view use the blue button "Add" to create a new short link. In the next step you can define the following properties:

| Property | Purpose | Mandatory |
|--|--|--|
| Short ID | Here you can define a custom short link name or us the "Generate Random Short ID" button to create a random short id. The short id is used in your short link for identification. | yes |
| Name | Enter a name to identify your short link within the others. F.e. if you want to create a short link for a specific marketing campaign you could name it "20250217_Baseball-Campaign. | yes |
| Description | Here you are free to add a description to your short link. | no |
| Target Type | The plugin allows you to link directly to a url or alternatively to an entity in your store. You can therefore link to a product or a category in addition to the direct URL. | yes |
| Rule | If you want to restrict the access to your short link (f.e. that it is only accessible for a certain time span) you can use the powerful rule builder of Shopware 6. Creat a rule according to your requirements and add it to your short link in this dropdown field. | no |
| Status Code | You can decide which status code is used while a user is redirected to the target of your short link. Possible status codes are 301, 302, 307 and 308. Read more on redirect status codes [here](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#redirection_messages). | yes |
| Active | You can set the status of your short link. With this you can create a short link in advance and activate it later or temporarily deactivate a short link. |  |

After you created your short link you'll find it under the following url:
https://www.your-shop.com/_short/YOUR_SHORT_ID

## Delete a short link

If your short link is no longer needed you can use the context menu in the list view to delete a short link. After deletion a user will see a 404 page instead of a redirection. **Pro tip**: Deactivate your short link instead of deleting it. That way you can see if it is used beyond deactivation.

# Statistics

You can see the usage of your short links by visiting the details page of a short link. On top of the page you'll find a diagram with a visualization of all event assigned to your short link.