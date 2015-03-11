Here are the basic steps to getting a development copy of nVentory up and running. Once you're ready to progress to a production-grade install see our [[ProductionSetup]] page.

If you're running on RHEL/Centos 5 or 6, you can simply run this script to set up your web server and Rails server: https://github.com/nventory/nventory/blob/master/server/install_centos6.sh. 

Otherwise, follow the steps below.

## Rails Server

  * Install MySQL (SQLite is no longer supported)
  * Install GraphViz
  * Install Ruby
  * Install Ruby Gems
  * Install dev tools (needed by several gems): gcc and gcc-c++
  * Install dependent gems
``` 
# Do not use Rails 2.3.9. That version has some known bug with session handling and will
# cause nVentory client to not authenticate correctly against the server.
# Rails 2.3.8 should be ok
gem install rails -v 2.3.2
gem install ruby-net-ldap
gem install hoe -v 2.6.2
gem install ruport -v 1.6.3 
gem install acts_as_reportable
gem install starling
gem install fast_xs
gem install fastercsv
gem install facter
# If you have problems installing the latest hpricot gem, try installing v0.7. (gem install hpricot -v0.7 )
gem install hpricot
gem install ruby-graphviz
gem install RedCloth
gem install mongrel
gem install unicorn
gem install is_graffitiable
gem install mislav-will_paginate --source http://gems.github.com/
```
  * Install mysql gem
    * You might have to specify where mysql_config is located
```
gem install mysql -- --with-mysql-config=/path/to/mysql_config
```
  * Download nVentory and unpack it, or check out the code from GitHub if you want the latest and greatest.
  * Startup MySQL
  * Create database:
    * Look at the nventory/config/database.yml file. Edit as necessary and ensure you've created the appropriate database in MySQL as well as user account and privileges.
    * Example:
```
$ mysql -u root -p
mysql> create database nventory;
mysql> create user 'nventory_user'@'localhost' identified by 'passypass';
mysql> grant all privileges on nventory.* to 'nventory_user'@'localhost';
```
  * Run the rails migration to create the nventory database schema
```
cd nventory/server/trunk && rake db:migrate
```
  * Startup Starling
```
# For Production env: 
starling -d -p 1151

# For Development env:
starling -d
```
  * Startup Workling Client
```
cd nventory/server && ruby script/workling-client
```
  * Startup nVentory
```
cd nventory/server && ruby script/server -p 8080
```

At this point you should be able to connect to http://<servername>:8080/

The default username/password is admin/admin.

You can click "Setup Sample Data" on the Dashboard if you want to populate your database with some demo data, node types, racks, hardware models, etc, to take a look around the application.

## Client

Once you have the server up and running you can try out the command line client. The Ruby and Perl clients work similarly, so you can try out either one. By default the client will try to talk to http://nventory/ For now point it to your test server by creating ~/.nventory.conf with "server = http://localhost:8080" (make sure not to add a trailing / to the server URL in .nventory.conf).

Since you're running the client without building and installing the client package you'll have to resolve dependencies manually for now. The Ruby client depends on the [[Facter|http://www.reductivelabs.com/projects/facter/]] library. This [[page|http://reductivelabs.com/trac/puppet/wiki/DownloadingPuppet]] has links to Facter packages for a variety of platforms. The Perl client depends on the following CPAN modules:

  * Crypt::SSLeay
  * libwww-perl
  * XML::LibXML
  * Digest::SHA1

Additionally, cdpr should be installed on the client for discovering switch/port combinations in Cisco environments and those supporting CDP.

These are often available as packages/ports/whatever for your OS.

The [[UsingNventory]] page has lots of examples of how to use the CLI.

To have the host check in and register with the server, run the client with the --register option. For example:

```
cd client/ruby && nv --register
```

Now you should be able to see your host in your nVentory server. If you run the client and get redirected to the login URL, then most likely it's because the autoreg username/password hasn't been setup correctly. The client uses the autoreg user to register with the server. Make sure the autoreg password matches up between the client and the server. On the client side, the password is in nventory.rb (Ruby) and Client.pm (Perl). On the server side, you can update the autoreg password using the Accounts page. 
