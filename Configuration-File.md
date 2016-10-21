### Configuration:

Change the configuration file to working according to the expected:
It is located in: `com/liferay/gs/testFramework/configuration.properties`

environment=`Home page URL`
> Example: http://www.google.com.br

linkToLogOut=`logout URL`
> Example: :8080/c/portal/logout

SeleniumGridMachine=`Access to Selenium Grid URL`
> Example: http://cloud-10-0-40-32:5555/wd/hub

browser=`browser default`
> Example: firefox, chrome, ie, phantomjs or default(for environment localhost)

time-out=`time out default`
> Example: 30 (defined time in seconds)

PhantomJS_Path=`Path to the executable of PhantomJS`
> Example: /executables/phantomjs-2.1.1-macosx/bin/phantomjs

GeckoDriver_Path=`Path to the executable of GeckoDriver`
> Example: /executables/geckodriver

PathWithAttachFiles=`Path where is located the images will be used on remote browsers.`
> Example: C:\\\\screenshots\\
