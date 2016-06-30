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

For details & available options see: https://www.dropbox.com/developers/documentation/http/documentation#users-get_account