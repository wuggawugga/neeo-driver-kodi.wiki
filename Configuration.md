The driver configuration is defined in `lib/Config.js`. 

* **localhost.http_port** - Port number for the internal web service. Try changing it, if you have trouble with thumbnails.
* **image_paths** - Directories containing static images. This is currently only the default thumbnail image.
* **thumbnail_default_image** - Filename for the default thumbnail image.
* **thumbnail_widths** - This defines the image sizes when using the image cache. 
* **image_cache_enabled** - This enables or disables the image cache.
* **kodi_greeting** - Defines the greeting message shown in Kodi, when the driver connects. Set to null to disable.
* **directory_page_size** - This is how many items are fetched per page in the directory browser. If you have trouble loading directories, try lowering this value and/or raising api_request_timeout.
* **api_connection_timeout** - Timeout for API connection attempts
* **api_request_timeout** - Timeout for individual API requests
* **api_reconnect_interval** - Time between reconnect attempts
* **api_keepalive_interval** - Time between keepalive messages

