## Create App User
```php
    $user = $box->User->createAppUser("Red Robin");
    $user->request(["is_sync_enabled","is_platform_access_only"]); // Request some fields from the User object.
    $user->delete(["notify"=>false, "force"=>true]);
```

## Get info about user on this token
```php
$user = $box->User->request();
echo "My name is ".$user->name."\n";
if($user->request(["is_platform_access_only"])->is_platform_access_only) {
   echo "Beep boop I am a robot and my generated email address is ".$user->login."\n";
} else {
   echo "And I logged in with my opposable thumbs to ".$user->login."\n";
}
```