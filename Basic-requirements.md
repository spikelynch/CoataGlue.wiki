**[Deployment Guide](./Deployment-Guide) / Next: [Perl Dependencies](./Perl-Dependencies)**
***

CoataGlue needs all of the following:

* Perl, with the libraries listed in [Perl Dependencies](./Perl-Dependencies)
* Admin access to a Fedora Commons repository (3.6 at least) via http.
* A ReDBox/Mint installation with an alerts directory writable from the host on which CoataGlue is running
* A Perl PSGI deployment environment for [Dancer](http://perldancer.org/).  We are using [Starman](http://search.cpan.org/~miyagawa/Starman-0.1000/lib/Starman.pm), but any PSGI deployment framework will do, and will likely depend on your own institution's web setup.
* A web server to host the actual datasets as stUTS is building its own systematic content (we are using [nginx](http://nginx.org/en/) but any standard web server will do)

We are running it on Linux (Fedora core 19) - it should work on other linuxen but we haven't tried this.  I wouldn't expect it to run on other OSs without some work.

***
**[Deployment Guide](./Deployment-Guide) / Next: [Perl Dependencies](./Perl-Dependencies)**