Custodia is built as an HTTP based pipeline where each stage of the process is pluggable.

# Main stages
* Authentication
* Authorization
* Request handling

## Authentication

Authentication is handled by a stackable set of arbitrary plugins (python modules referenced in the configuration file).
If any of the authentication plugins returns a negative answer the request is aborted with a 403 error. If any returns a positive answer then the request is allowed to proceed to the next phase. If none of the aplugins returns either a positive or negative answer the request fails, as by default access is denied.

## Authorization

Authorization is also handled by a stackable set of plugins, however in this case plugins are ordered.
As soon as one plugin returns a positive or negative answer the request can pass to the next stage or is refused. If no plugin retuirns a positive or negative answer the request is, of course, refused, as by default access is denied.

## Request handling

Request handling is also pluggable and depends mostly on the path used in the request. Multiple handlers can be used, and each will be associated to a path.
Handlers can be arbitrarily complex, custodia provides a default handler called 'secrets', this handler can manage access to secrets using various request message types (currently simple or key-exchange-message).
