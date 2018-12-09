## Create App User
```php
    $user = $box->User->create("Red Robin");
    $user->request(["is_sync_enabled","is_platform_access_only"]); // Request some fields from the User object.
    $user->delete(["notify"=>false, "force"=>true]);
```

## Get info about user on this token
```php
$user = $box->User->request();
echo "My name is ".$user->name;
```