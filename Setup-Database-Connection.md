# Setting up a database connection #

## If you are not running on XAMPP

If you are not running on XAMPP, you have to create the "CD Collection Demo" table by running `sql/tables/cds.sql`. If you are running XAMPP this table is already there.

```
CREATE TABLE `cds` (
  `cd_id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `cd_title` varchar(200) CHARACTER SET latin1 COLLATE latin1_general_ci 
      DEFAULT NULL,
  `cd_title_seo` varchar(200) DEFAULT NULL,
  `cd_artist` varchar(200) CHARACTER SET latin1 COLLATE latin1_general_ci 
      DEFAULT NULL,
  `cd_year` int(11) DEFAULT NULL,
  PRIMARY KEY (`cd_id`),
  UNIQUE KEY `cd_title_seo` (`cd_title_seo`)
) ENGINE=MyISAM AUTO_INCREMENT=2 DEFAULT CHARSET=latin1

```

## If you are running XAMPP

The example provided by "Apache Friends" (Kai Oswald Seidler, Kay Vogelgesang and Carsten Wiedmann) use `titel`, `interpret` and `jahr` instead of `cd_title`, `cd_artist` and `cd_year`.

## Configure, Ready, Go!

Now you should setup a connection to a MySQL database. Set the following constants accordingly:

  * **\_DB\_USER** - the username
  * **\_DB\_PASS** - the password
  * **\_DB\_HOST** - the MySQL server hostname
  * **\_DB\_NAME** - the name of the database that is to be selected

Barebone MVC is now ready for development! You can now write Your first Barebone MVC Application.

