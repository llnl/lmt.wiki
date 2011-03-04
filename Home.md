The Lustre Monitoring Tool (LMT) monitors Lustre File System servers (MDT, OST, and LNET routers). It collects data using the Cerebro monitoring system and stores it in a MySQL database. Graphical and text clients are provided which display historical and real time data pulled from the database. 

LMT3 has been tested with Lustre 1.8.3 and has following new features:

* New ltop that works directly with Cerebro and has an expanded display.
* Auto-configuration of MySQL database (lustre config is determied on the fly)
* Improved error handling and logging (configurable)
* New config file
* Code improvements for maintainability 

To get started, see the [[Installation]] wiki page.  Information for signing up for the [lmt-discuss mailing list](Mailing Lists) is also available.

[[arch.png]]