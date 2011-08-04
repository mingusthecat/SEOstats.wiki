SEOstats gathers data from several service providers (such as Google, Yahoo, Bing etc.). Each service provider has its own child class that extend the main class SEOstats. 

    |class.seostats.php
    |-modules.php
    |-|-seostats.google.php
    |-|-seostats.yahoo.php
    |-|-seostats.bing.php

If you want to contribute new methods for a service provider that is not included yet, add the following head comment block and name the file as described.

    <?php
        /**
         *  PHP class SEOstats
         *
         *  @class      SEOstats_newClass
         *  @package    class.seostats
         *  @link       https://github.com/eyecatchup/SEOstats/
         *  @updated    YYYY/MM/DD
         *  @author     Stephan Schmitz <eyecatchup@gmail.com>,
         *              Your name <email.account@emailprovider.tld>
         *  @copyright  2010-present, Stephan Schmitz, Your name
         *  @license    GNU General Public License (GPL)
         *
         *  @filename   ./seostats.newclass.php
         *  @desc       Child class of SEOstats, extending the main class
         *              by methods for {serviceProvider}
         *
         *  @changelog
         *  date        author              change(s)
         *  YYYY/MM/DD  Your name           first commit
         */

    class SEOstats_newClass extends SEOstats
    {

    }
    ?>
    
