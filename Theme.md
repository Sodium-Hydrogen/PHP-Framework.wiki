# Themes #

All files for a theme go in `/resources/theme/`. There are only two important files to
have when creating a theme:

## page/index.php ##
This file is called whenever the framework detects that a user is trying to access a page
as defined by those listed in the pages or posts table in the database. These can be customized
by following the logged in header link to `Update Content`.

To load the content that should be displayed [`get_url`](#get_url) is will give you the requested
page/post and [`fetch_content`](#fetch_content) will get all information associated with the target
page. It is also suggested to support a footer and the information can be accessed by using
[`get_all_footers`](#get_all_footers).

## page/error.php ##
This is the default page for errors. The `$_GET['error']` variable should contain the error as a
string that has been requested. If you don't want to code your own error messages you can use
[`get_error_message`](#get_error_message) to get the default messages for the provided code.

Also if you would like the server to send these error messages have the server use a custom error
page of `/index.php?error=ERRORCODE`. For example this is how Apache would look
```
ErrorDocument 404 /index.php?error=404
```

----
