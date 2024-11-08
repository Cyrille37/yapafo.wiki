Welcome to the yapafo wiki!

# Description
Yapafo is a PHP-based library for reading and writing OpenStreetMap data. It may be used to develop both OpenStreetMap-editing batches and web-based editing applications.

# Dependencies
Yapafo requires PHP version 7.4 -> 8.3.

Look at `composer.json`.

# Configuration

When the OSM_Api class is instantiated default options are set for development.

you can specify somes configuration options:
* url (mandatory): default DEV. URL of the API instance to be used, use OSM_Api::URL_PROD_UK for the main OpenStreetMap server
* url4Write (optional): default NULL. API instance where changesets must be sent, by default, the "url" parameter will be used for writing changesets
* simulation (bool): default ON.specify whether the changes should be written.

See .env.example for 

Library options may be changed any time with the `setOption($key,$value)`.