# Node backend file structure:

1) middleware: operates directly on the raw Request and Response objects; work done: authenticn and authorizn
2) router: determines which code should handle it; performs: method and path matching, parameter extraction
3) controller: translates HTTP constructs into pure programming types, and vice versa; work done: Pulls raw strings and objects out of req.params, req.query, req.body, and req.user, type casing(eg. convertg strings to native types), response formatting(json)
4) service: contains the core domain rules of your application; Returns pure native objects, booleans, or void back to the Controller—or throws standard application exceptions.