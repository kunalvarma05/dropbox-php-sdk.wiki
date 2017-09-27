Working with Shared Links and Folders
=====================================
Currently the SDK doesn't have dedicated methods for interacting with the [Sharing endpoints](https://www.dropbox.com/developers/documentation/http/documentation#sharing), similar to how you have dedicated methods to **[get metadata of files/folders](https://github.com/kunalvarma05/dropbox-php-sdk/wiki/Working-with-files#get-filefolder-metadata)** or **[upload a file](https://github.com/kunalvarma05/dropbox-php-sdk/wiki/Upload-and-Download-Files#auto-file-upload)**.

## However, the SDK can still make requests to the sharing endpoints (or any Dropbox API endpoint) and fetch/decode data.

For example, you can create a Shared Link like this:

```php
/**
* Assuming you have configured the DropboxApp class
* @see https://github.com/kunalvarma05/dropbox-php-sdk/wiki/Configuration
*/
$dropbox = new Dropbox($app);
$pathToFile = "/public/photos/193112912";

$response = $dropbox->postToAPI("/sharing/create_shared_link_with_settings", [
    "path" => $pathToFile
]);

$data = $response->getDecodedBody();

var_dump($data);
```
