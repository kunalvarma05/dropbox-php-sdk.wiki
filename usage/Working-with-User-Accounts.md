Working with User Accounts
==========================

### Get Current Account
Get current authorized user's account.

**Example**
```php
$account = $dropbox->getCurrentAccount();

//Id
$account->getAccountId();

//Name
$account->getDisplayName();

//Email
$account->getEmail();

//Profile Pic URL
$account->getProfilePhotoUrl();

//Account Type
$account->getAccountType();
```

The [`getCurrentAccount()`](../blob/master/src/Dropbox/Dropbox.php#L1135) method will return an instance of the [`Account`](../blob/master/src/Dropbox/Models/Account.php) model.

For details & available options see: https://www.dropbox.com/developers/documentation/http/documentation#users-get_current_account

### Get Account
Get a User's account.

**Example**
```php
$accountId = "dbid:AAH4f99T0taONIb-OurWxbNQ6ywGRopQngc";
$account = $dropbox->getAccount($accountId);

//Id
$account->getAccountId();

//Name
$account->getDisplayName();

//Email
$account->getEmail();

//Profile Pic URL
$account->getProfilePhotoUrl();

//Account Type
$account->getAccountType();
```

The [`getAccount()`](../blob/master/src/Dropbox/Dropbox.php#L1154) method will return an instance of the [`Account`](../blob/master/src/Dropbox/Models/Account.php) model.

For details & available options see: https://www.dropbox.com/developers/documentation/http/documentation#users-get_account

### Get Batch Account
Get multiple accounts.

**Example**
```php
$accountIds = [
"dbid:AAH4f99T0taONIb-OurWxbNQ6ywGRopQngc",
"dbid:AADRW_KJHkjHihoi8iujbJ78nmbB8jbKB98",
"dbid:AAH7e48H2kapNKb-OaONIbNQRop6ywGQngc",
];

$accounts = $dropbox->getAccounts($accountIds);

//All Accounts
$accounts->all();

//First Account
$account = $accounts->first();

//Name
$account->getDisplayName();

```

The [`getAccounts()`](../blob/master/src/Dropbox/Dropbox.php#L1173) method will return an instance of the [`AccountList`](../blob/master/src/Dropbox/Models/AccountList.php) model which extends the [`ModelCollection`](../blob/master/src/Dropbox/Models/ModelCollection.php) model.

For details & available options see: https://www.dropbox.com/developers/documentation/http/documentation#users-get_account_batch

### Get Space Usage
Get Space Usage for the current user's account

**Example**
```php
$accountSpace = $dropbox->getSpaceUsage();

//Space Used
$used = $accountSpace['used'];

//Space Allocated
$allocated = $accountSpace['allocated'];
```

The [`getSpaceUsage()`](../blob/master/src/Dropbox/Dropbox.php#L1190) method will return an array with the account's space usage details. Here's a sample response:

```json
{
    "used": 314159265,
    "allocation": {
        ".tag": "individual",
        "allocated": 10000000000
    }
}
```

For details & available options see: https://www.dropbox.com/developers/documentation/http/documentation#users-get_space_usage

[**<< Detailed Usage Guide**](Usage)