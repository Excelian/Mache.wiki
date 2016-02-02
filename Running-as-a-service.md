It is possible to run the RESTful Mache service as a system service using a wrapper. Running the REST service in this way has a number of advantages such as automatic restarts and better integration with existing service reporting/monitoring. 

The Yet Another Java Service Wrapper ([YAJSW](http://yajsw.sourceforge.net/)) is used to provide the service wrapper for Mache, YAJSW is an Apache licensed project that provides wrappers to managed UNIX/Windows/OSX services.

To configure the Mache REST Service to run under YAJSW the following steps are required

1. Download YAJSW and extract to a sensible location, once the service is installed if the location needs to be altered then the service will need to be reinstalled
2. Create a mache folder within the extracted folder
3. Copy the chosen/customised groovy start script into the mache file along with the mache-vertx dependency and any further dependencies
4. Edit the conf\wrapper.conf as required, the example below specifies the example MongoConfig.groovy as a start script. The wrapper.conf should be edited to include your chosen groovy start script, the name of the service may also be customised as required.

   ***Note that if the configuration requires alteration once installed it is safest to uninstall the service before making the change***
   ```
   # The Mache REST Service start groovy file to be executed
   wrapper.groovy=mache/MongoConfig.groovy
   
   # Required jar files 
   wrapper.java.classpath.1=lib/extended/groovy/*.jar
   wrapper.java.classpath.2=mache/*.jar
   
   # Service name, uninstall before changing if present
   # This name is also used on unix systems and so its recommended to avoid spaces
   wrapper.ntservice.name = Mache_REST_Service
   wrapper.ntservice.displayname = Mache_REST_Service
   wrapper.ntservice.description = Mache_REST_Service
   wrapper.ntservice.starttype=AUTO_START
   ```
5. Once the wrapper has been configured the service can be installed by running the appropriate script (bat/installService.bat on Windows and bin/installDaemon.sh on Unix based operating systems).
6. The service will be stopped by default it can be started using the appropriate start script (startService.bat/startDaemon.sh)

The service will now be running and should listen on the configured port. Further documentation on YAJSW can be found in the docs directory, examples for various scenarios also exist in the scripts directory.