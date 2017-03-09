Upload and Download Files
=========================
### The Dropbox File
The [DropboxFile](../blob/master/src/Dropbox/DropboxFile.php) class represents a file to be uploaded. Before uploading a file to Dropbox, you need to instantiate a `DropboxFile` class. It's not mandatory, to pass a `DropboxFile` class instance, since you can pass the path to the file instead.

```php
use Kunnu\Dropbox\DropboxFile;

$dropboxFile = new DropboxFile(__DIR__ . "/Hello-World.txt");
```

### Auto File Upload
Upload a File to Dropbox, either in a single request or in chunks, automatically. This is the recommended method to upload a file.

**Example**
```php
$file = $dropbox->upload($dropboxFile, "/My-Hello-World.txt", ['autorename' => true]);

//Uploaded File
$file->getName();
```

The [`upload()`](../blob/master/src/Dropbox/Dropbox.php#L773) method will return the [`FileMetadata`](../blob/master/src/Dropbox/Models/FileMetadata.php) of the uploaded file.

For details & available options see: https://www.dropbox.com/developers/documentation/http/documentation#files-upload

### Simple File Upload
Upload a File to Dropbox in a single request.

**Example**
```php
$file = $dropbox->simpleUpload($dropboxFile, "/My-Hello-World.txt", ['autorename' => true]);

//Uploaded File
$file->getName();
```

The [`simpleUpload()`](../blob/master/src/Dropbox/Dropbox.php#L799) method will return the [`FileMetadata`](../blob/master/src/Dropbox/Models/FileMetadata.php) of the uploaded file.

For details & available options see: https://www.dropbox.com/developers/documentation/http/documentation#files-upload

### Chunked File Upload
Upload a File to Dropbox in chunks.

**Example**
```php
//File size (bytes)
$fileSize = 400000000;

//Chunk Size
$chunkSize = $filSize / 4;

$file = $dropbox->uploadChunked($dropboxFile, "/game-of-thrones-fan-trailer.mp4", $filesize, $chunkSize, ['autorename' => true]);

//Uploaded File
$file->getName();
```

The [`uploadChunked()`](../blob/master/src/Dropbox/Dropbox.php#L952) method will return the [`FileMetadata`](../blob/master/src/Dropbox/Models/FileMetadata.php) of the uploaded file.

For details & available options see: https://www.dropbox.com/developers/documentation/http/documentation#files-upload

### Upload File by URL

#### Save URL
Save a specified URL into a file in user's Dropbox.

**Example**
```php
$asyncJobID = $dropbox->saveUrl("/my-logo.png", 'http://mywebsite.com/wp-content/uploads/2016/06/logo.png');
```

The [`saveUrl()`](../blob/master/src/Dropbox/Dropbox.php#L710) method will return a `asyncJobID` (Async Job ID). The `asyncJobID` string is an id that can be used to obtain the status of the asynchronous job using the `checkJobStatus` method.

For details & available options see: https://www.dropbox.com/developers/documentation/http/documentation#files-list_folder-save_url

#### Check Job Status
Check the status of a `saveUrl` job.

**Example**
```php
$asyncJobID = $dropbox->saveUrl("/my-logo.png", 'http://mywebsite.com/wp-content/uploads/2016/06/logo.png');

//Check Status
$status = $dropbox->checkJobStatus($asyncJobID);

//Job Successful. File saved.
if ($status instanceof FileMetadata) {
    $file = $status;
    echo $file->getName();
} elseif ($status === "in_progress") {
    echo "Processing job...";
} elseif ($status === "failed") {
    echo "Job Failed!";
} else {
    echo $status;
}


```

The [`checkJobStatus()`](../blob/master/src/Dropbox/Dropbox.php#L739) method will either return the [`FileMetadata`](../blob/master/src/Dropbox/Models/FileMetadata.php) of the saved file upon success or the job `status`, which could be either `in_progress` or `failed`.

For details & available options see: https://www.dropbox.com/developers/documentation/http/documentation#files-list_folder-save_url-check_job_status

### Download File
Download a file.

**Example**
```php
$file = $dropbox->download("/my-logo.png");

//File Contents
$contents = $file->getContents();

//Save file contents to disk
file_put_contents(__DIR__ . "/logo.png", $contents);

//Downloaded File Metadata
$metadata = $file->getMetadata();

//Name
$metadata->getName();
```

### Downloading directly to file

This method is recommended, especially when downloading large files. (Thanks [@xgin](https://github.com/xgin)!)

**Example**
```php
// Download and the save the file at the given path
$file = $dropbox->download("/my-large-file.mp4", '/path-to-save-file-to.mp4');

//Downloaded File Metadata
$metadata = $file->getMetadata();

//Name
$metadata->getName();
```

The [`download()`](../blob/master/src/Dropbox/Dropbox.php#L1072) method will return the [`File`](../blob/master/src/Dropbox/Models/File.php) model.

For details & available options see: https://www.dropbox.com/developers/documentation/http/documentation#files-download

[**<< Detailed Usage Guide**](Usage)
