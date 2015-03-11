This page covers the topics needed to set up a production-grade installation of nVentory. If you're just getting started see our GettingStarted page.

## Application Code
* Store your copy of nVentory in a version control system (Subversion, CVS, git, etc.) At a minimum you'll have to modify a few config files in the stock distribution. You'll want to keep track of those modifications. And if you have a central VCS system you've probably already got backups configured for it, so you don't have to worry about backing up your copy of nVentory separately.

## Environments
* Set up a staging environment. Always launch to staging before launching to production. This allows you to catch database migration errors and other deployment issues before production, and gives you a last chance to do some smoke testing and user acceptance testing. This can be done with a virtual machine so that it doesn't use up a whole box.
* If you have more than one colo, datacenter, or server room then build a BCP environment in one of the secondary locations, configure database replication to this environment. This allows you to continue to provide nVentory service in the event that you lose the primary datacenter.

## Web/App Server
The way Rails apps are usually run in production is with a standard HTTP server (Apache or nginx) listening on the user-visible ports (80 and 443, or whatever), proxying to a set of Ruby web servers (unicorn, thin, etc.) running on some set of high ports. If you followed our [[GettingStarted]] instructions you already have unicorn, so you just have to configure it to run in production mode, and configure your choice of standard HTTP server to proxy to it.
* Have at least two web/app servers and load balance them, either with a hardware load balancer or a of the software load balancers like haproxy and some clustering software.
* Configure your web server to support SSL so that logins can be done over SSL (see below).

## Database Server
* Set up a user with a password in your database server specifically for nVentory. Grant it permissions on the nVentory database only. In config/database.yml configure nVentory to use this account. Use different passwords in your different environments.
* Configure some form of database replication so that your database server is not a single point of failure. The options here vary greatly depending on your choice of database server, but you should at least have a warm standby to which you can manually switch your application servers.
* Configure database backups. All nVentory data is stored in the database, so you just have one place to worry about backups (besides your version control system where you store your copy of the nVentory code).
* Configure application and database servers so that SQL traffic goes over SSL. Some database servers support this natively, if not then we recommend using stunnel.

## Security
* Change the password of the admin user, or if you have sufficient real people accounts set to admins (such that it is unlikely that all of you will forget your passwords at once) then you could just delete the admin user.
* Change the password of the autoreg user. You'll have to change it in the client code as well.
* Turn on the ssl_requirement plugin for the login page by uncommenting the SslRequirement line in app/controllers/application.rb and the ssl_required line at the top of app/controllers/login_controller.rb. This will redirect any non-HTTPS access of the login page to HTTPS (and redirect any HTTPS access of any other page to HTTP).
