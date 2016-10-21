### Existing Classes:
1. Base of Tests Class:
<br> 1.1. Apply the rule `ScreenshotRule`, this rule took a screenshot in the exact moment of the test fail.
<br> 1.2. Define the behavior of beforeClass()
<br> 1.3. Define the behavior of afterClass()
2. Selenium Class
3. Configuration Class
4. Utils Class
<br>4.1. **Methods**
<br>4.1.1. getPathOfImageFile()
<br>4.1.2. setPathToAttachFile(imageExtension)
<br>4.1.3. removeScreenshots()
<br>4.2. **Date**
<br>4.2.1. dateCurrent()
<br>4.2.2. dateFutureDay()
<br>4.2.3. dateFutureYear()
<br>4.2.4. datePastDay()
<br>4.3. **Wait**
<br>4.3.1. findElementWithFluentWait(By, Function<By, ExpectedCondition<R>>...)
<br>4.3.2. findElementWithWaitDriver(By, Function<By, ExpectedCondition<R>>...)
<br>4.3.3. getFluentWait()
<br>4.3.4. getWaitDriver()
<br>4.3.5. waitLongTime()
<br>4.3.6. waitMediumTime()
<br>4.3.7. waitShortT3me()
<br>4.4. **Keys**
<br>4.4.1. getAttachFilePath()
<br>4.4.2. getGeckoDriverPath()
<br>4.4.3. getLinkToLogOut()
<br>4.4.4. getPhantomJSPath()
<br>4.4.5. getSeleniumGridMachine()
<br>4.4.6. getTimeOut()
<br>4.4.7. getUrlToHome()
