## GUI
The standard method to accessing and navigating nVentory, is via the web GUI.  You can access it by just going to the URL with your standard browser interface http://mynventoryserver/.

## CLI

For those that prefer a command line, there are two clients - one written in perl and the other in ruby.  These clients allow you to query nVentory and update or delete objects on the command line.

See [[CLI]]

## Ruby and Perl libraries

In between running the CLI and talking directly to the web service there are the Ruby and Perl libraries we provide. Both are included in the nVentory client packages. The CLI scripts use the libraries and are currently your best bet for figuring out how to use the library code.  

See [[Ruby API Library|RubyAPI]] & See [[Perl API Library|PerlAPI]]

## Web Service

Most users should use the Ruby or Perl libraries mentioned above, but if you have unique requirements you might need to talk directly to the web service.

nVentory provides a RESTful web service. Most web UI URLs can be turned into the equivalent XML/REST URL by appending .xml

Using nodes as an example:

GET all nodes, POST to create a node: http://nventory.example.com/nodes.xml

GET a single node, PUT to update, DELETE to remove: http://nventory.example.com/nodes/1.xml

Nodes support arbitrary searches (other models will support this in the future). You can get the fields which you can search on via http://nventory.example.com/nodes/field_names.xml You GET from the all nodes URL above with search terms as parameters. I.e. http://nventory.example.com/nodes.xml?name=ftp&asset_tag=1234 That will do a substring search against those fields. To perform an exact search prepend exact_ to the field name, i.e. http://nventory.example.com/nodes.xml?exact_name=ftp

Any action other than GET requires authentication, by submitting an authenticated session id in a cookie along with your request. If you send a GET to the service without a session id cookie the response will include a new session id. You can then POST a user name and password to the login controller (/login/login) to authenticate that session id. That session id can then be used for any future POST/PUT/DELETE activity. The client libraries are a good reference for code that goes through this process.

## REST API

If you're going to write your own code to directly interact with nVentory's [[REST API|RestAPI]].

## Client Config File

The command line clients and libraries can be configured via /etc/nventory.conf and/or $HOME/.nventory.conf

**server**
By default the clients will try to talk to http://nventory/  Your server URL can be configured with `server = http://myserver`

**proxy_server**
If a proxy server is required to reach your nventory server.  `proxy_server = http://myproxy:8080`

**sso_server**
If your environment has a web-based single sign-on authentication service then the client can be configured to authenticate against it rather than against nVentory's native authentication system.  You may have to fiddle code a bit in addition to configuring the your SSO server's URL.  We welcome feedback on how to improve this feature and make it more generic.

**ca_file**
Path to a file with SSL certificate authority certificates.  If the client is configured to talk to an https URL and you set ca_file or ca_path then the client will require that the server's certificate validate against one of the cert's in ca_file/ca_path.

**ca_path**
Similar to ca_file, but a directory configured in the [http://www.openssl.org/docs/ssl/SSL_CTX_load_verify_locations.html format] OpenSSL expects for a CApath (one file per cert named after the hash of the cert subject).  ca_path provides better performance if you have lots of certificates, ca_file is easier to deal with.

**dhparams**
The Diffie-Hellman parameters used as part of the SSL connection process.  nVentory comes with a set and there's no need to generate your own, but a new set can be generated via "openssl dhparam" if desired.  If this file is not present the Ruby SSL library will warn that it is using its internal default set of parameters.  In other words you almost certainly don't need to worry about this setting.
