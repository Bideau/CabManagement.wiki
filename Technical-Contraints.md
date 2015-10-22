# **Technical Contraints**
* Server : Raspberry Pi
   1. HTTP WebService

      Flask/Python or Apache HTTPD either mod_php or CGI Python.
   2. Pub/Sub Service

      Use the WebSockets protocol. Language? Your choice.
   3. Database? Your choiec. Sqlite, mariadb/mysql are fine.
* Clients
   1. Cab device : Intel Galileo (Arduino IDE)
   2. Monitors; two kinds must be implemented:

      Mobile platform (iOS or Android; dependent on what will be assigned to your team at the start of the project)

      PC (GNU/Linux or Windows): either Java, Qt or .Net