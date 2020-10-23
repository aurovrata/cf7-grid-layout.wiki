The following are various notes for developers looking to build extensions for this plugin.

As and when a developer reaches out to me on the plugin forum for information, I will update this page, slowly building up the documentation.

# Form pre-load request
... _watch this space_ ...
# Form client-side JS, HTML, CSS
... _watch this space_ ...
# Form submission request
NOTE: The CF7 plugin uses a custom REST api request point to submit the form.  This has some limitation as well as obvious advantages.
## Logged-in users not accessible.
The CF7 plugin author is not open to collaboration unfortunately and as a result many code issues go unfixed, one such issue is the failure to add a `_wpnonce` to the AJAX REST requests, resulting in the logged-in users information not being accessible in the server request. 

This plugin resolves this by inserting a hidden nonce field to specifically address this issue.



## Data processing

