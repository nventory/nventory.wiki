This page documents the process of releasing a new version of nVentory to the public.
* Make sure your changes are checked into trunk
* Make sure the code passes the test suite (hah, ok, we still need to write that)
* Update VER in Makefile
* Run `make tag`
* Commit those changes to git and push
* Run `make dist` (you can just skip through the PGP/GPG step for now if you don't have a public PGP key)
* Send an email to [https://lists.sourceforge.net/lists/listinfo/nventory-users nventory-users] announcing the release
