Upload and Download Files
=========================

### Save URL (Upload File by URL)
Save a specified URL into a file in user's Dropbox.

**Example**
```php
$asyncJobID = $dropbox->saveUrl("/my-logo.png", 'http://mywebsite.com/wp-content/uploads/2016/06/logo.png');

```

The [`saveUrl()`](../blob/master/src/Dropbox/Dropbox.php#L710) method will return a `asyncJobID` (Async Job ID). The `asyncJobID` string is an id that can be used to obtain the status of the asynchronous job using the `checkJobStatus` method.

For available options see: https://www.dropbox.com/developers/documentation/http/documentation#files-list_folder-save_url

### Check Job Status (Upload File by URL)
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

For available options see: https://www.dropbox.com/developers/documentation/http/documentation#files-list_folder-save_url-check_job_status