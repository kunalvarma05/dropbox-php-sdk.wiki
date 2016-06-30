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

For details & available options see: https://www.dropbox.com/developers/documentation/http/documentation#files-get_metadata

### List Folder Contents
Get the contents of a Folder.

**Example**
```php
$listFolderContents = $dropbox->listFolder("/");

//Fetch Items
$items = $listFolderContents->getItems();

//Fetch Cusrsor for listFolderContinue()
$cursor = $listFolderContents->getCursor();

//If more items are available
$hasMoreItems = $listFolderContents->hasMoreItems();
```

The [`listFolder()`](../blob/master/src/Dropbox/Dropbox.php#L361) method will return an instance of the [`MetadataCollection`](../blob/master/src/Dropbox/Models/MetadataCollection.php) model.


```php
$listFolderContents = $dropbox->listFolder("/");

//Fetch Items (Returns an instance of ModelCollection)
$items = $listFolderContents->getItems();

//All Items
$items->all();

//First Item
$items->first();

//Last Item
$items->last();
```

Further calling the [`getItems()`](../blob/master/src/Dropbox/Models/MetadataCollection.php#L116) method of the `MetadataCollection` model, will return an instance of the [`ModelCollection`](../blob/master/src/Dropbox/Models/ModelCollection.php) model, which extends the awesome [Collection](https://github.com/tightenco/collect/blob/master/src/Illuminate/Support/Collection.php) class. See it's [Available methods](https://laravel.com/docs/collections#available-methods).

For details & available options see: https://www.dropbox.com/developers/documentation/http/documentation#files-list_folder

### List Folder Continue
Paginate through all files and retrieve updates to the folder, using the cursor retrieved from listFolder or listFolderContinue.

**Example**
```php
$listFolderContents = $dropbox->listFolder("/");

//Process listFolder Items
...

//If more items are available
if ($listFolderContents->hasMoreItems()) {
    //Fetch Cusrsor for listFolderContinue()
    $cursor = $listFolderContents->getCursor();

    //Paginate through the remaining items
    $listFolderContinue = $dropbox->listFolderContinue($cursor);

    $remainingItems = $listFolderContinue->getItems();
}
```

The [`listFolderContinue()`](../blob/master/src/Dropbox/Dropbox.php#L390) method will return an instance of the [`MetadataCollection`](../blob/master/src/Dropbox/Models/MetadataCollection.php) model, same as the `listFolder` method.

### List Folder Latest Cursor
Get a cursor for the folder's state.

**Example**
```php
//Fetch the latest cursor
$cursor = $dropbox-listFolderLatestCursor("/Public");

//Use this cursor to check if any files/folders where modified
//post this cursor was obtained
$modifiedItems = $dropbox->listFolderContinue($cursor)->getItems();
```

The [`listFolderLatestCursor()`](../blob/master/src/Dropbox/Dropbox.php#L408) method will return a `cursor`.

Using this `cursor` with the [`listFolderContinue()`](../blob/master/src/Dropbox/Dropbox.php#L390) method will return an instance of the [`MetadataCollection`](../blob/master/src/Dropbox/Models/MetadataCollection.php) model, with the files/folders that have been modified since the `cursor` was obtained with `listFolderLatestCursor` method.

For details & available options see: https://www.dropbox.com/developers/documentation/http/documentation#files-list_folder-get_latest_cursor

### List Revisions
Get Revisions of a File

**Example**
```php
$revisions = $dropbox->listRevisions("/hello-world.txt", ["limit" => 3]);

//All Revisions
$revisions->all();

//First Revision
$revisions->first();

//Last Revision
$revisions->last();
```

The [`listRevisions()`](../blob/master/src/Dropbox/Dropbox.php#L445) method will return an instance of the [`ModelCollection`](../blob/master/src/Dropbox/Models/ModelCollection.php) model, which extends the awesome [Collection](https://github.com/tightenco/collect/blob/master/src/Illuminate/Support/Collection.php) class. See it's [Available methods](https://laravel.com/docs/collections#available-methods).

For details & available options see: https://www.dropbox.com/developers/documentation/http/documentation#files-list_revisions

### Search
Search a folder for files/folders.

**Example**
```php
$searchQuery = "hello world";
$searchResults = $dropbox->search("/", $searchQuery, ['start' => 0, 'max_results' => 5]);

//Fetch Items
$items = $searchResults->getItems();

//Fetch Cusrsor for calling search() with the `start` parameter/option for pagination
$startCursor = $searchResults->getCursor();

//If more items are available
if ($searchResults->hasMoreItems()) {
    //Pagination
    $moreSearchResults = $dropbox->search("/", $searchQuery, ['start' => $startCursor, 'max_results' => 5]);
}
```

The [`search()`](../blob/master/src/Dropbox/Dropbox.php#L481) method will return an instance of the [`SearchResults`](../blob/master/src/Dropbox/Models/SearchResults.php) model, which extends the [`MetadataCollection`](../blob/master/src/Dropbox/Models/MetadataCollection.php) model.


```php
$searchQuery = "hello world";
$searchResults = $dropbox->search("/", $searchQuery, ['start' => 0, 'max_results' => 5]);

//Fetch Items (Returns an instance of ModelCollection)
$items = $searchResults->getItems();

//All Items
$items->all();

//First Item (Returns an instance of SearchResult)
$item = $items->first();

//Get the type of match, that was found for the result
$item->getMatchType();

//Get the Metadata of the File or Folder
$item->getMetadata();
```

Further calling the [`getItems()`](../blob/master/src/Dropbox/Models/MetadataCollection.php#L116) method of the `SearchResults` model, will return an instance of the [`ModelCollection`](../blob/master/src/Dropbox/Models/ModelCollection.php) model, where each item will be an instance of the [`SearchResult`](../blob/master/src/Dropbox/Models/SearchResult.php) model.

For details & available options see: https://www.dropbox.com/developers/documentation/http/documentation#files-search

### Create Folder
Create a folder at the given path

**Example**
```php
$folder = $dropbox->createFolder("/My Folder");

//Name
$folder->getName();
```

The [`createFolder()`](../blob/master/src/Dropbox/Dropbox.php#L509) method will return an instance of the [`FolderMetadata`](../blob/master/src/Dropbox/Models/FolderMetadata.php) model.

For details & available options see: https://www.dropbox.com/developers/documentation/http/documentation#files-create_folder

### Delete File/Folder
Delete a file or folder at the given path

**Example**
```php
$deletedFolder = $dropbox->delete("/My Folder");

//Name
$deletedFolder->getName();
```

The [`delete()`](../blob/master/src/Dropbox/Dropbox.php#L535) method will return an instance of the [`DeletedMetadata`](../blob/master/src/Dropbox/Models/DeletedMetadata.php) model.

For details & available options see: https://www.dropbox.com/developers/documentation/http/documentation#files-delete

### Restore File
Restore a file to the specific version

**Example**
```php
$revision = "rev:a1c10ce0dd78";
$restoredFile = $dropbox->restore("/Hello-World.txt", $rev);

//Name
$restoredFile->getName();
```

The [`restore()`](../blob/master/src/Dropbox/Dropbox.php#L535) method will return an instance of either of the [`FileMetadata`](../blob/master/src/Dropbox/Models/FileMetadata.php), [`FolderMetadata`](../blob/master/src/Dropbox/Models/FolderMetadata.php) and [`DeletedMetadata`](../blob/master/src/Dropbox/Models/DeletedMetadata.php) models.

For details & available options see: https://www.dropbox.com/developers/documentation/http/documentation#files-restore

### Move File/Folder
Move a file or folder to a different location

**Example**
```php
$file = $dropbox->move("/Private/Hello-World.txt", "/Public/Hello-World.txt");

//Name
$file->getName();
```

The [`move()`](../blob/master/src/Dropbox/Dropbox.php#L558) method will return an instance of either of the [`FileMetadata`](../blob/master/src/Dropbox/Models/FileMetadata.php), [`FolderMetadata`](../blob/master/src/Dropbox/Models/FolderMetadata.php) and [`DeletedMetadata`](../blob/master/src/Dropbox/Models/DeletedMetadata.php) models.

For details & available options see: https://www.dropbox.com/developers/documentation/http/documentation#files-move

### Copy File/Folder
Copy a file or folder to a different location

**Example**
```php
$file = $dropbox->copy("/Private/Hello-World.txt", "/Public/Hello-World.txt");

//Name
$file->getName();
```

The [`copy()`](../blob/master/src/Dropbox/Dropbox.php#L558) method will return an instance of either of the [`FileMetadata`](../blob/master/src/Dropbox/Models/FileMetadata.php), [`FolderMetadata`](../blob/master/src/Dropbox/Models/FolderMetadata.php) and [`DeletedMetadata`](../blob/master/src/Dropbox/Models/DeletedMetadata.php) models.

For details & available options see: https://www.dropbox.com/developers/documentation/http/documentation#files-copy

### Get Copy Reference
Get a copy reference to a file or folder. This reference string can be used to save that file or folder to another user's Dropbox by passing it to `saveCopyReference()`.

**Example**
```php
$copyReference = $dropbox->getCopyReference("/Hello-World.txt");

//Get Reference
$copyReference->getReference();
```

The [`getCopyReference()`](../blob/master/src/Dropbox/Dropbox.php#L632) method will return an instance of the [`CopyReference`](../blob/master/src/Dropbox/Models/CopyReference.php) model.

For details & available options see: https://www.dropbox.com/developers/documentation/http/documentation#files-copy_reference-get

### Save Copy Reference
Save a copy reference returned by `getCopyReference` to the user's Dropbox.

**Example**
```php
$copyReference = $dropbox->getCopyReference("/Hello-World.txt");

//Get Reference
$reference = $copyReference->getReference();

//Save Copy Reference
$file = $dropbox->saveCopyReference("/My-Hello-World.txt", $reference);

//Name
$file->getName();
```

The [`saveCopyReference()`](../blob/master/src/Dropbox/Dropbox.php#L632) method will return an instance of either of the [`FileMetadata`](../blob/master/src/Dropbox/Models/FileMetadata.php) and [`FolderMetadata`](../blob/master/src/Dropbox/Models/FolderMetadata.php) models.

For details & available options see: https://www.dropbox.com/developers/documentation/http/documentation#files-copy_reference-save

### Get Temporary Link
Get a temporary link to stream contents of a file.

**Example**
```php
$temporaryLink = $dropbox->getTemporaryLink("/my-logo.png");

//Get File Metadata
$file = $temporaryLink->getMetadata();

//Get Link
$temporaryLink->getLink();
```

The [`getTemporaryLink()`](../blob/master/src/Dropbox/Dropbox.php#L686) method will return an instance of the [`TemporaryLink`](../blob/master/src/Dropbox/Models/TemporaryLink.php) model.

For details & available options see: https://www.dropbox.com/developers/documentation/http/documentation#files-get_temporary_link

### Get Thumbnail
Get a thumbnail for an image file.

**Example**
```php
//Available sizes: 'thumb', 'small', 'medium', 'large', 'huge'
$size = 'small'; //Default size

//Available formats: 'jpeg', 'png'
$format = 'jpeg'; //Default format

$file = $dropbox->getThumbnail('/my-logo.jpg', $size, $format);

//Get File Contents
$contents = $file->getContents();

//Save File Contents to Disk
file_put_contents(__DIR__ . "/my-logo.jpg", $contents);

//Get File Metadata
$file->getMetadata();
```

The [`getThumbnail()`](../blob/master/src/Dropbox/Dropbox.php#L686) method will return an instance of the [`Thumbnail`](../blob/master/src/Dropbox/Models/Thumbnail.php) model.

For details & available options see: https://www.dropbox.com/developers/documentation/http/documentation#files-get_thumbnail

### [Uploading and Downloading Files](Upload-and-Download-Files)

[**<< Detailed Usage Guide**](Usage)