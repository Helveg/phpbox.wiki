## Create App User
    $user = $box->User->create("Red Robin");
    $user->delete(["notify"=>false, "force"=>true]);