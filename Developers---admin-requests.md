The Smart Grid attempts to re-organise the CF7 admin management to bring it back into the fold of the WordPress core framework.  The CF7 was developed at a time when little to no admin hooks were made available to customise the dashboard, the author did a great job, but today the plugin is in dire need of a re-write.  The Smart Grid does this for the admin requests, and you will notice that the form table and editor are handled using the `edit.php` and `post.php` admin pages.

# Loading scripts/stylesheets on the editor.

The Smart Grid ensures that all JS/CSS resources are loaded only on the relevant pages.  2 action hooks are provided to ease the loading of resources on the relevant pages so that you don't have to redo the checks.

`cf7sg_enqueue_admin_editor_styles` action fired when styles are loaded on the form editor page.

`cf7sg_enqueue_admin_editor_scripts` action fired when scripts are loaded on the form editor page

`cf7sg_enqueue_admin_table_styles` action fired when styles are loaded on the form table page

`cf7sg_enqueue_admin_table_scripts` action fired when scripts are loaded on the form table page
