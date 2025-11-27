**Until merged with master branch - the mobile template is currently only available on the development branch!.**

**If you use the develop branch the valid_template settings will be ignored in ownsettings.php**
In that case you can skip the comments below. All templates are selectable then in normal settings

Create an `ownsettings.php` file in the root of your spotweb installation with the following contents:

`<?php`
`$settings['valid_templates'] = array('we1rdo' => 'we1rdo', 'mobile' => 'mobile');`

1. Go to `Config ` -> `Change preferences` 
2. Select "mobile" for `Template for mobiles` 
3. Select "mobile" for `Template for tablets` 
4. click `Change`.

**DO NOT CHANGE Template for non-mobile devices! if you do then follow the steps below to recover:**

To undo, use an `Admin` account.

1. Go to `Config ` -> `User & group management` 
2. Select the user for which you want to change the template. 
3. Click on the marker on the right of the screen for that user. 
4. Select "we1rdo" for `Template for mobiles` 
5. Select "we1rdo" for `Template for tablets` 
6. click `Change`.



