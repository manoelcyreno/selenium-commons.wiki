### Existing Classes:
1. Base of Tests Class:
<br> 1.1. Apply the rule `ScreenshotRule`, this rule took a screenshot in the exact moment of the test fail.
<br> 1.2. Define the behavior of beforeClass()
<br> 1.3. Define the behavior of afterClass()

2. Selenium Class

3. Configuration O.S. Class

4. Common Classes

<br>4.1. **SeleniumCommonMethods**
<br>4.1.1. **setPathToAttachFile(imageExtension):** Save one image on "reports/screenshots/" (local environment) on Grid is the image is saved on path defined on defaultProperties.properties on "PathWithAttachFiles" variable.
<br>4.1.2. **getPathOfImageFile():** Return the path of the image saved on (local environment)
<br>4.1.3. **removeScreenshots():** Delete the screenshot saved on "/reports/screenshots/", that start with "Screenshot_"
<br>4.1.4. **addPortletOnScreen(portletName, column):** Add the portlet on Screen, but to do this, the user should inform the portlet name and the column that the portlet will appear
<br>4.1.5. **removeAllPorlets():** Remove all portlets from the current screen
<br>4.1.6. **removeAllSpecificPorlets(partOfPortletID):** Remove all specific portlets from the current screen, but to do this the user should inform any part of the portlet ID, that all portlets with this part of ID to be removed.

<br>4.2. **SeleniumDateMethods**
<br>4.2.1. **dateFutureYear():** Return the current day on the next year.
<br>4.2.2. **dateFutureDay():** Return the day +1 of the current day ("tomorrow").
<br>4.2.3. **dateCurrent():** Return the current day.
<br>4.2.4. **datePastDay():** Return the day -1 of the current day, ("yesterday").

<br>4.3. **SeleniumWaitMethods**
<br>4.3.1. **waitShortTime():** Wait 0,4 seconds.
<br>4.3.2. **waitMediumTime():** Wait 1 second.
<br>4.3.3. **waitLongTime():** Wait 2 seconds.
<br>4.3.4. **findElementWithWaitDriver(By, Function<By, ExpectedCondition>...):** Return the WebDriverWait element, with the implicit timeout defined on parameter "time-out" saved on defaultProperties.properties file. This method is using the getWaitDriver(), however, I recommend the use of this wait when the element that you are waiting haven't the relationship with JavaScript function and if you are using Java 8, because this method uses a lambda expression.
<br>4.3.5. **findElementWithFluentWait(By, Function<By, ExpectedCondition>...):** Return the element that are using the FluentWait, with the implicit timeout defined on parameter "time-out" saved on defaultProperties.properties file. This method is using the getFluentWait(), however, I recommend the use of this wait when the element that you are waiting have the relationship with JavaScript function and if you are using Java 8, because this method uses a lambda expression.
<br>4.3.6. **getWaitDriver():** Return the WebDriverWait element, with the implicit timeout defined on parameter "time-out" saved on defaultProperties.properties file. I recommend the use of this wait when the element that you are waiting haven't the relationship with JavaScript function.
<br>4.3.7. **getFluentWait():** Return the FluentWait element, with the implicit timeout defined on parameter "time-out" saved on defaultProperties.properties file. I recommend the use of this wait when the element that you are waiting have the relationship with JavaScript function.

<br>4.4. **SeleniumReadPropertyKeys**
<br>4.4.1. **getTimeOut():** Return the value of the parameter "time-out" saved on defaultProperties.properties file, but if not exist on "defaultProperties.properties" file, then will use the default value "10".
<br>4.4.2. **getAttachFilePath():** Return the value of the parameter "PathWithAttachFiles" saved on defaultProperties.properties file.
<br>4.4.3. **getPlatformName():** Return the value of the parameter "browser" saved on defaultProperties.properties file, this parameter is the driver that will be used.
<br>4.4.4. **getUrlToHome():** Return the value of the parameter "environment" saved on defaultProperties.properties file, but if not exist on "defaultProperties.properties" file, then will use the default value "http://localhost:8080".
<br>4.4.5. **getLinkToLogOut():** Return the value of the parameter "linkToLogOut" saved on defaultProperties.properties file, but if not exist on "defaultProperties.properties" file, then will use the default value "/c/portal/logout".
<br>4.4.6. **getSeleniumGridMachine():** Return the value of the parameter "SeleniumGridMachine" saved on defaultProperties.properties file.
<br>4.4.7. **getSeleniumGridDocker():** Return the value of the parameter "SeleniumGridDockerPath" saved on defaultProperties.properties file.
<br>4.4.8. **getPhantomJSPath():** Return the path of the PhantomJS driver must be installed.
<br>4.4.9. **getGeckoDriverPath():** Return the path of the gecko driver driver must be installed.
<br>4.4.10. **getChromeDriverPath():** Return the path of the chrome driver driver must be installed.
<br>4.4.11. **getSeleniumPropertyKeysFilePath():** Return the path of the SeleniumPropertyKeys.properties must be installed.
<br>4.4.12. **DRIVER:** Return the webdriver configured to be used according the value defined on "getPlatformName()". This variable will used a lot of times in your code, when you will make any interaction with the browser.