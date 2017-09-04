## Setup steps:

The configuration file (`com/liferay/gs/testFramework/configuration.properties`) of the framework set just 3 variables.

defaultPropertiesFile=`/opt/liferay/defaultProperties.properties`
PhantomJS_Path=`/opt/liferay/web_drivers/phantomjs/bin/phantomjs`
GeckoDriver_Path=`/opt/liferay/web_drivers/geckodriver`
ChromeDriver_Path=`/opt/liferay/web_drivers/chromedriver`

## How to use

### Unix O.S.

The user must create this folder in the directory: `/opt/liferay/web_drivers`
- For use the geckoDriver the user need make the download of the `geckoDriver` and put inside the folder previously created.
- For use the chromeDriver the user need make the download of the `chromedriver` and put inside the folder previously created.
- For use the PhantomJS Driver the user need make the download of the `PhantomJS` and put inside the folder previously created.

The user need create a new file `defaultProperties.properties` on `/opt/liferay/`. Like the example below:

    environment=http://localhost:8080
    linkToLogOut=/c/portal/logout
    SeleniumGridMachine=http://cloud-10-0-40-32:5555/wd/hub
    OR
    SeleniumGridDockerPath=http://localhost:4444/wd/hub 
    
    #The browser atribute to use SELENIUM GRID should be received: firefox, chrome, ie.
    #For use a localhost configuration (Selenium IDE) set to use:
    #'defaultFF' for use the Firefox browser 
    #'defaultGC' for use the Google Chrome browser
    #'phantomjs' to use PhantomJS Headless browser
    #'defaultGCHeadless' Google Chrome Headless browser.
    #'dockerGC' to use docker with Selenium grid hub with Google Chrome
    browser=defaultGCHeadless
    time-out=10
    
    #The standard of the files should be: 01.jpg until 05.jpg
    #This Path will be used on Remote Browsers (by Selenium Grid)
    PathWithAttachFiles=C:\\\\screenshots\\

### Windows O.S.

The user must create this folder in the directory: `C:/Liferay/web_drivers`
- For use the geckoDriver the user need make the download of the `geckoDriver` and put inside the folder previously created.
- For use the chromeDriver the user need make the download of the `chromedriver` and put inside the folder previously created.
- For use the PhantomJS Driver the user need make the download of the `PhantomJS` and put inside the folder previously created.

The user need create a new file `defaultProperties.properties` on `C:/Liferay/`. Like the example below:

    environment=http://localhost:8080
    linkToLogOut=/c/portal/logout
    SeleniumGridMachine=http://cloud-10-0-40-32:5555/wd/hub
    OR
    SeleniumGridDockerPath=http://localhost:4444/wd/hub 
    
    #The browser atribute to use SELENIUM GRID should be received: firefox, chrome, ie.
    #For use a localhost configuration (Selenium IDE) set to use:
    #'defaultFF' for use the Firefox browser 
    #'defaultGC' for use the Google Chrome browser
    #'phantomjs' to use PhantomJS Headless browser
    #'defaultGCHeadless' Google Chrome Headless browser.
    #'dockerGC' to use docker with Selenium grid hub with Google Chrome
    browser=defaultGCHeadless
    time-out=10
    
    #The standard of the files should be: 01.jpg until 05.jpg
    #This Path will be used on Remote Browsers (by Selenium Grid)
    PathWithAttachFiles=C:\\\\screenshots\\

environment=`Home page URL`
> Example: http://localhost:8080

Remember to setup the URL in your @before 
> UtilsKeys.DRIVER.get(UtilsKeys.getUrlToHome());

linkToLogOut=`logout URL`
> Example: /c/portal/logout

SeleniumGridMachine=`Access to Selenium Grid URL`
> Example: http://cloud-10-0-40-32:5555/wd/hub

browser=`defaultGCHeadless`
> Example: firefox, chrome, ie (This three are used by Selenium Grid) 'defaultFF' (for environment localhost, this use the Firefox browser) or 'defaultGC' (for environment localhost, this use the Google Chrome browser) or 'defaultGCHeadless' (for environment localhost, this use the Google Chrome Headless browser)

time-out=`time out default`
> Example: 10 (defined time in seconds)

PathWithAttachFiles=`Path where is located the images will be used on remote browsers.`
> Example: C:\\\\screenshots\\
