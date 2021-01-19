The Smart Grid attempts to re-organise the CF7 admin management to bring it back into the fold of the WordPress core framework.  The CF7 was developed at a time when little to no admin hooks were made available to customise the dashboard, the author did a great job, but today the plugin is in dire need of a re-write.  The Smart Grid does this for the admin requests, and you will notice that the form table and editor are handled using the `edit.php` and `post.php` admin pages.

# Loading scripts/stylesheets on the editor.

The Smart Grid ensures that all JS/CSS resources are loaded only on the relevant pages.  2 action hooks are provided to ease the loading of resources on the relevant pages so that you don't have to redo the checks.

`cf7sg_enqueue_admin_editor_styles` action fired when styles are loaded on the form editor page.

`cf7sg_enqueue_admin_editor_scripts` action fired when scripts are loaded on the form editor page

`cf7sg_enqueue_admin_table_styles` action fired when styles are loaded on the form table page

`cf7sg_enqueue_admin_table_scripts` action fired when scripts are loaded on the form table page

# Pointers 

the Smart grid has a number of dismissible [pointers](https://wptavern.com/create-your-own-custom-pointers-in-the-wordpress-admin) to help users identify new functionality on a page.  It also has a filter for developers to add their own pointers when adding additional components on the form admin pages,

```
/**
 * Filter to add custom pointers for user iterface.
 * @var array $pointers an array of $pointer_id=>array($content, $arrow, $valign) key/value pairs to filter.  The key is the pointer id to identify which ones the user has dismissed.  The value is an array with the message $content, the position of the $arrow (left|right|top|bottom), the vertical alignment ($valign) of the box (center|top|bottom).
 * @return array an array of pointers, which will be checked agains the current user.
 */
$filter_pointers = apply_filters("cf7sg_plugin_pointers-{$screen->id}", array());
```
the `$screen->id` is the current page screen object (see [get_current_screen()](https://developer.wordpress.org/reference/functions/get_current_screen/)).