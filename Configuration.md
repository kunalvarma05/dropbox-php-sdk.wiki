
Configuration
=============
Firstly, the [DropboxApp](../blob/master/src/Dropbox/DropboxApp.php) class needs to be configured with the **client_id** and **client_secret** obtained from the [Dropbox Developer App Dashboard](https://www.dropbox.com/developers/apps), by creating an Application.

```php
use Kunnu\Dropbox\DropboxApp;

$app = new DropboxApp("client_id", "client_secret");
```

*If you already have an **access token**, you can pass it to the constructor above as the third argument.*

```php
$app = new DropboxApp("client_id", "client_secret", 'access_token');
```

The [`Dropbox`](../blob/master/src/Dropbox/Dropbox.php) service class is required to work with the Dropbox API. To configure the Dropbox service class, an instance of the above created **DropboxApp** needs to be passed as the first parameter.

```php
use Kunnu\Dropbox\Dropbox;

$dropbox = new Dropbox($app);
```

[**Advanced Configuration**](Advanced-Configuration)

Quickstart
==========
The usage is quite simple. The **Dropbox** service class houses all the methods (most of them, for now) needed to interact with the Dropbox API.

```php
use Kunnu\Dropbox\Dropbox;
use Kunnu\Dropbox\DropboxApp;

//Configure Dropbox Application
$app = new DropboxApp("client_id", "client_secret", "access_token");

//Configure Dropbox service
$dropbox = new Dropbox($app);

//Get File Metadata
$fileMetadata = $dropbox->getMetadata("/helloworld.txt");

//File Name
$fileMetadata->getName();
```

[**Detailed Usage Guide**](usage/Usage.md)