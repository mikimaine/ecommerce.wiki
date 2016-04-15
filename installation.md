====== INSTALLING INNOVATE ECOMMERCE FRAMEWORK  ======

=== Minimum Requirements ==
 1. Server Requirements 
    * PHP Version 5.6.17 
    * MySql Version 5
    * Webserver (Apache)
 2. Application Requirement
    * Composer [[http://getcomposer.org|get it here]] ( If you download the composer version of innovate)
There are 2 ways of installing innovate 

1. Through composer (Recommended) 

This is the recommended way of installing the framework and also easy to update in the future. After you successfully installed composer on your system, use Terminal or cmd(on windows) and go to the directory you want to install this framework (probably your document root) type this command

  `composer create-project mikimaine/ecommerce your-project-name ` 
  
When you run the above command composer will find the latest version of the project and install it on your local machine. 

Now you have to go and rename example.env (( That is found inside the root of the framework))  file into .env And change the values inside the .env file in to your credentials. 


Now make sure you make the storage directory is writable. Also give your application a unique key using 
  `php innovate key:generate`
This will create a unique key for your copy of the framework  

It is time to migrate your database and seed them 
 ` php innovate migrate`
And 
  `php innovate db:seed`
Will create the tables and seed them with minimum data needed to start it.  

Now go to http://yourdomain/public/

== That's It! you now have a working INNOVATE installed and ready to kick some competitors  ==

2. Download the installer version 

If you download the installer version [[http://www.tmgproduction.com/innovate|From here]] then simply extract the files in to your document root and from your browser go to http://installation-directory/install and follow on screen instructions.   

== That's It! you now have a working INNOVATE installed and ready to kick some competitors  ==

==== Next Step is   ====  
 [[ Getting started with the Backend ]]
   
   