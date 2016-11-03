How to connect the dots in a rails app:

## Given path, find controller:

* `config/routes.rb` defines this mapping, using function calls.  
* To view all possible mappings, run `rake routes`.  `rake routes | grep foo` filters the output.
* Notice the same path with a different http method (GET vs POST, etc) will map to a different controller method.

## Given controller, find view template:

* `app/views` is organized parallel to `app/controllers`  
* By default, the name of the controller method is the same as the name of the view template file.  
  * ex: `UsersController#show` will render `app/views/users/show.html.haml`

* Overrides of the default will look like:
  * `render "sometemplatename"`:  renders the file of that name in the corresponding view directory
    * ex: `render "show"` renders `app/views/
  * `render "path/to/somtemplate":  renders the file of that name using `app/views` as a "root"  

I'm sure there's more stuff that should be in this file but I can't think of it for now.
