Working with files
==================

### Get File/Folder Metadata
Get the Metadata for a file or folder.

**Example**
```php
$file = $dropbox->getMetadata("/hello-world.txt");
```

With options:
```php
$file = $dropbox->getMetadata("/hello-world.txt", ["include_media_info" => true, "include_deleted" => true]);
```

Fetch file details:
```php
//Id
$file->getId();

//Name
$file->getName();

//Size
$file->getSize();
```

The [`getMetadata()`](../blob/master/src/Dropbox/Dropbox.php#L334) method will return an instance of the [`FileMetadata`](../blob/master/src/Dropbox/Models/FileMetadata.php) model.

For available options see: https://www.dropbox.com/developers/documentation/http/documentation#files-get_metadata