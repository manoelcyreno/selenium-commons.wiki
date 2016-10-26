### Configuration:

The configuration file (`com/liferay/gs/testFramework/configuration.properties`) of the framework set just 3 variables.

defaultPropertiesFile=`/opt/liferay/defaulProperties.properties`
PhantomJS_Path=`/opt/liferay/web_drivers/phantomjs/bin/phantomjs`
GeckoDriver_Path=`/opt/liferay/web_drivers/geckodriver`

## How to use

The user must create this folder in the directory: `/opt/liferay/web_drivers`
- For use the geckoDriver the user need make the download of the `geckoDriver` and put inside the folder previously created.
- For use the PhantomJS Driver the user need make the download of the `PhantomJS` and put inside the folder previously created.

The user need create a new file `defaulProperties.properties` on `/opt/liferay/`. Like the example below:

    environment=http://www.google.com.br
    linkToLogOut=:8080/c/portal/logout
    SeleniumGridMachine=http://cloud-10-0-40-32:5555/wd/hub
    
    #The browser atribute to use SELENIUM GRID should be received: firefox, chrome, ie.
    #For use a localhost configuration (Selenium IDE) set to use "default" for use the Firefox or phantomjs.
    browser=default
    time-out=30
    
    #The standard of the files should be: 01.jpg until 05.jpg
    #This Path will be used on Remote Browsers (by Selenium Grid)
    PathWithAttachFiles=C:\\\\screenshots\\

environment=`Home page URL`
> Example: http://www.google.com.br

linkToLogOut=`logout URL`
> Example: :8080/c/portal/logout

SeleniumGridMachine=`Access to Selenium Grid URL`
> Example: http://cloud-10-0-40-32:5555/wd/hub

browser=`browser default`
> Example: firefox, chrome, ie (This three are used by Selenium Grid) phantomjs or default(for environment localhost, the default use the Firefox browser)

time-out=`time out default`
> Example: 30 (defined time in seconds)

PathWithAttachFiles=`Path where is located the images will be used on remote browsers.`
> Example: C:\\\\screenshots\\
