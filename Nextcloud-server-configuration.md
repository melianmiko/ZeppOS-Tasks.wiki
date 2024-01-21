Due to limitations of Zepp application, Tasks app can't perform `PROPFIND`, `PUT` and other non-standard HTTP-requests.
But CalDAV protocol, which is used in communication with Nextcloud, accepts only this methods. So, to use Tasks app with
your Nextcloud server, you must configure your web-server to be able to override HTTP method from special `X-Http-Method`
header.

## Configuration for nginx

If you're using nginx to proxy your nextcloud server, add these 4 lines to your `location` section to allow HTTP method 
override:

```conf
location / {
    ...
    # HTTP method override hook
    if ($http_x_http_method = '') {
        set $http_x_http_method $request_method;
    }
    proxy_method        $http_x_http_method;
    ...
}
```

## Configuration for Apache2
WIP.