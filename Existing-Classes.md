### Existing Classes:
1. Base of Tests Class:
<br> 1.1. Apply the rule `ScreenshotRule`, this rule took a screenshot in the exact moment of the test fail.
<br> 1.2. Define the behavior of beforeClass()
<br> 1.3. Define the behavior of afterClass()

2. Selenium Class

3. Configuration O.S. Class

4. Common Classes

<br>4.1. **SeleniumCommonMethods**
<br>4.1.1. **getPathOfImageFile():** Return the path of the image saved on (local environment)
<br>4.1.2. **setPathToAttachFile(imageExtension):** Save one image on "reports/screenshots/" (local environment) on Grid is the image is saved on path defined on defaultProperties.properties on "PathWithAttachFiles" variable.
<br>4.1.3. **removeScreenshots():** Delete the screenshot saved on "/reports/screenshots/", that start with "Screenshot_"
<br>UPDATE TOPICS.

<br>4.2. **SeleniumDateMethods**
<br>4.2.1. **dateCurrent():** Return the current day.
<br>4.2.2. **dateFutureDay():** Return the day +1 of the current day ("tomorrow").
<br>4.2.3. **dateFutureYear():** Return the current day on the next year.
<br>4.2.4. **datePastDay():** Return the day -1 of the current day, ("yesterday").

<br>4.3. **SeleniumWaitMethods**
<br>4.3.1. **findElementWithFluentWait(By, Function<By, ExpectedCondition>...):** Return the element that are using the FluentWait, with the implicit timeout defined on parameter "time-out" saved on defaultProperties.properties file. This method are using the getFluentWait(), however I recommend the use of this wait when the element that you are waiting have relationship with JavaScript function and if you are using Java 8, because this method use a lambda expression.
<br>4.3.2. **findElementWithWaitDriver(By, Function<By, ExpectedCondition>...):** Return the WebDriverWait element, with the implicit timeout defined on parameter "time-out" saved on defaultProperties.properties file. This method are using the getWaitDriver(), however I recommend the use of this wait when the element that you are waiting haven't relationship with JavaScript function and if you are using Java 8, because this method use a lambda expression.
<br>4.3.3. **getFluentWait():** Return the FluentWait element, with the implicit timeout defined on parameter "time-out" saved on defaultProperties.properties file. I recommend the use of this wait when the element that you are waiting have relationship with JavaScript function.
<br>4.3.4. **getWaitDriver():** Return the WebDriverWait element, with the implicit timeout defined on parameter "time-out" saved on defaultProperties.properties file. I recommend the use of this wait when the element that you are waiting haven't relationship with JavaScript function.
<br>4.3.5. **waitLongTime():** Wait 2 seconds.
<br>4.3.6. **waitMediumTime():** Wait 1 second.
<br>4.3.7. **waitShortTime():** Wait 0,4 seconds.

<br>4.4. **SeleniumReadPropertyKeys**
<br>4.4.1. **getAttachFilePath():** Return the value of the parameter "PathWithAttachFiles" saved on defaultProperties.properties file.
<br>4.4.2. **getGeckoDriverPath():** Return the path of the geckodriver driver must be installed.
<br>4.4.3. **getLinkToLogOut():** Return the value of the parameter "linkToLogOut" saved on defaultProperties.properties file, but if not exist on "defaultProperties.properties" file, then will use the default value "/c/portal/logout".
<br>4.4.4. **getPhantomJSPath():** Return the path of the PhantomJS driver must be installed.
<br>4.4.5. **getSeleniumGridMachine():** Return the value of the parameter "SeleniumGridMachine" saved on defaultProperties.properties file.
<br>4.4.6. **getTimeOut():** Return the value of the parameter "time-out" saved on defaultProperties.properties file, but if not exist on "defaultProperties.properties" file, then will use the default value "10".
<br>4.4.7. **getUrlToHome():** Return the value of the parameter "environment" saved on defaultProperties.properties file, but if not exist on "defaultProperties.properties" file, then will use the default value "http://localhost:8080".
UPDATE TOPICS.