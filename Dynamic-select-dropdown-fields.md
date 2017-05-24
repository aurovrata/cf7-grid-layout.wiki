This is a powerful new tag introduced with this plugin.  You will find it listed as a 'dynamic dropdown' tag among the cf7 list of tags above and below the UI/CodeMirror editors.

It allows you to build dynamic lists for dropdown fields.  It gives you 3 possible options to create/maintain your list,
### Taxonomy lists
You can create a new list which is stored as a taxonomy on your site and you can edit the terms from the form editor 'Information' metabox located at the top right corner of the page.  Each term you add in the taxonomy will be listed in your dropdown.  This functionality was introduced because CF7 dropdown fields are not easy to maintain within a form, prone to errors.
![dynamic list](https://raw.githubusercontent.com/aurovrata/cf7-grid-layout/master/screenshots/screenshot-10.png) 
### Posts title list
You can instead chose existing post titles as your list options.  This allows for much richer data constructs on your site.  This is useful if you have a form with users need to select options that represent custom-posts in your site. You can further reduce the posts to be displayed by selecting terms from one of its associated taxonomy.  In this example I wish to display a dropdown with a list forms from which a user can register form, but I have differentiated my  forms between partial forms which are used to build final forms.
![dynamic list](https://raw.githubusercontent.com/aurovrata/cf7-grid-layout/master/screenshots/screenshot-11.png) 
### Custom list
The last option is to create your own custom list by using a filter hook and programmatically passing a list of option_value=>option_text pairs to load in your form.  This is especially useful if you to filter dropdown options according to a particular user or some other function.
