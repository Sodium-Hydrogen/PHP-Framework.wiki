##### Documentation on all the functions provided by `/resources/phpScripts/functions.php` #####

To use the authentication page with your own script require `load.php` so anything in the
root directory would use:
```
require_once("resources/phpScripts/load.php");
```
And this will load the needed variables into `$_SESSION` _Use `$_SESSION["vars"]` (it is also
an associated array) to prevent overwriting any important variables._

To check if a user is logged in `$_SESSION["user"]` should be set so
```
if(isset($_SESSION["user"])){
  ...
}
```
will only run the code in the if statement if a user is logged in and `$_SESSION["permissions"]`
contains an integer value of their permissions and
```
if($_SESSION["permissions"] > 90){
  ...
}
```
will create an admin only area requiring permissions greater than 90 to run that code.

----
