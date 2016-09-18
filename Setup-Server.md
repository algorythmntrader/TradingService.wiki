#Setup Server  
  
* **First,** you need to install SQL Server on the machine where you wan't to run the Server application - the Express Edition would work fine. It possible to have a SQL Server Instance as database server on a dedicated machine but I recommend to start with having it all on same instance.  
* Create a new Database named "DataServer".  
* Execute the "script.sql".
* Edit the table "Users" and enter one or more "Login" and "Password" and under "Active" enter true.  
* **Than,** copy the Server application to any path of your choice and start the executable.  
* Here you need to edit some fields in "Data Feeds" and "Connection Services" tabs.  
* In Data Feeds you could enter the LMAX credential if you have a demo or live account. In case you don't enter anything here the LMAX adapter would just not work. The Simulated Datafeed can be used anyway.  
* The Connection Services contains one adapter to edit. There is the IP address from location where you Server is hosted. By default the local host is set. Currently the port is set to :4504 and should kept.  2nd you need to set the DT Port to :8732.  
* Press Start Button and wait for some response from "State" columns.  
* **Last,** edit "DataBaseIAutentification.set" from you Server folder. There is a phrase like "Data Source= ....", you need to enter the name of you database instance. Just replace the current string after "=" with you instance name.  
* If all is fine you would see the cache count is increasing after a while.
  
That's it!