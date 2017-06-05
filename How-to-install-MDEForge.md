*  Install current version of mongoDB and create an empty db called MDEForge,
*  Import data from /mdeforge/src/main/resources/utils/ClearMongoDB.js script file,
*  Download apache tomcat e unzip it in a folder,
*  Configure tomcat7 in Eclipse (http://www.coreservlets.com/Apache-Tomcat-Tutorial/tomcat-7-with-eclipse.html#undefined)
*  Download and install Maven,
*  Clone MDEForge from Github and import it in Eclipse,
*  Update project from maven menu in Eclipse or run maven command "mvn package" (this operation download all required dependencies).
*  Set basePath and basePathLucene  In /src/main/resources/cfg.properties file  to 2 local temporary folders.
*  Run project on server.