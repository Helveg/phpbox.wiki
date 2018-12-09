After establishing a connection, token and valid `$box` you can browse your root folder. Keep in mind that you're always viewing as either a service account or as an app/managed user and that you can only see the items that they collaborate on or own. If you're seeing an empty directory try to create some items or collaborations.

## Basic operations
```php
$root = $box->Folder->request("0"); // Root folder object and mini folder objects in the item_collection.
$folder = $root->getFolders()[0]->request(); // Fetch first folder in root folder and request its full folder object.
$create = $folder->create("Bojack"); // Create a folder "Bojack" inside the first folder in root.
$create->delete(); // Delete it again.
```