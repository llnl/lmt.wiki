The Lustre Monitoring Tool is divided into three parts.

The _lmt-server-agent_ package contains Cerebro metric plugins that run on
Lustre servers.  Their job is to read Lustre /proc values and push the data
into the Cerebro monitoring network.

The _lmt-server_ package contains a Cerebro monitor plugin that pulls data
from the Crebro monitoring network, and pushes it into the MySQL database.
It also contains the *ltop* client and other utilities for administering LMT.

The _lmt-gui_ package contains the GUI (*lwatch*) and text (*lstat*) cilents.
These programs speak only MySQL API and can display data from multiple
_lmt-server_ instances.

[[arch.png]]

Generally people configure one MySQL database per "Lustre cluster", where
each Lustre cluster has one or more file systems participating in the same
Cerebro monitoring network.  Although it is possible to have a site-wide MySQL
database for all Lustre file systems, this is not commonly done.
