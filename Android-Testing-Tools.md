##Introduction  
Success in any Test Automation (TA) effort lies in identifying the right tool for automation. A detailed analysis of various tools must be performed before selecting a tool. This requires a lot of effort and planning. The effort and learning obtained during tool evaluation will in turn help during the execution of the TA project.  

 1. Current testing methods  
    Current testing method is Manual testing, so what’s Manual testing?  
    Manual Testing is a process carried out to find the defects. In this method the tester plays an important role as end user and verify all features of the application to ensure that the behavior of the application. The Manual Testing is very basic type of testing which helps to find the bugs in the application under test.  

 2. Issue with current method  
    The problem with Manual testing as the following:  
      - To execute the test cases every time tester required same amount of time  
      - Repeat several times to check for fault finding and check the error has been fixed.  
      - To execute the Build verification testing is very mundane and tiresome in Manual testing.  
      - Manual testing is slow. Running tests manually can be very time consuming.  
      - Difficult to manage and confusing when the number of errors more.  
      - Manual testing is less reliable while executing test cases every time.  

 3. Proposed solution to issue (automated testing)  
    All of these issues have been checked manually outlined above, has forced us to look for another way to fix and replace. One of our recommendations is that automated testing tools. Because automated testing overcome all limitations of manual testing.  

## Selecting automated testing tool  
Tool evaluation is indeed a process in itself and requires a lot of research irrespective of who does the evaluation. The above listed process allows for you to make an informed decision with regards to the best tool to assist you with your software test automation effort. 
 1. Tool that seems fit  
    Tools that seems fit that the Testing Support Library, it can meet almost all the requirements and the most striking.

 2. Features of the Testing Support Library
      - The Android framework includes an integrated testing framework that helps you test all aspects of your application and the SDK tools include tools for setting up and running test applications.  
      - Whether you are working in Android Studio, or Eclipse with ADT or working from the command line, the Testing Support Library helps you set up and run your tests within an emulator or the device you are targeting.  
      - Free, open-source, and runs on most major OS platforms.  

 3. Advantages over the manual test:  
    Testing Support Library is automated testing. Difference between Manual Testing and Automation Testing as the following:  

|                    Manual Testing                      |                     Automation Testing                  |
| ------------------------------------------------------ | ------------------------------------------------------- | 
| Manual testing will be used when the test case only needs to runs once or twice. | Automation testing will be used when need to execute the set of test cases tests repeatedly. |
| Manual testing will be very useful while executing test cases first time & may or may not be powerful to catch the regression defects under frequently changing requirements.      | Automation testing will be very useful to catch regressions in a timely manner when the code is frequently changes.      | 
| Manual testing is less reliable while executing test cases every time. Using manual software testing it may not be perform test cases execution with same precision. | Automation tests will help to perform same operation precisely each time.      | 
| Simultaneously testing on different machine with different OS platform combination is not possible using manual testing. To execute such task separate testers are required. | Automation testing will be carried out simultaneously on different machine with different OS platform combination.      | 
| To execute the test cases every time tester required same amount of time. | Once Automation test suites are ready then less testers are required to execute the test cases.      | 
| No programming can be done to write sophisticated tests which fetch hidden information. | Using Automation testing, Testers can program complicated tests to bring out of sight information.      | 
| Manual testing is slower than automation. Running tests manually can be very time consuming.  | Automation runs test cases significantly faster than human resources.      | 
| Manual testing requires less cost than automating it. | Initial cost to automate is more than manual testing but can be used repetitively.      | 
| It is preferable to execute UI test cases using manual testing. | Sometimes can’t automate the UI test cases using automation testing.      | 
| To execute the Build Verification Testing is very mundane and tiresome in Manual testing. | Automation testing is very useful for automating the Build Verification Testing & it is not mundane and tiresome.      |   

 4. Advantages over monkey talk and eggplant  
    Advantages of Testing Support Library  
    - Test case is independent from the process in which tested application works. So it can be used in places where are used additional libraries or activity is run in other process also useful if for test needed switching between several applications. (Therefore, it can be run parallel with other processes, and can be easily switched back and forth between projects?)   
    - We can test ANY Android applications, including Google’s installed apps such as Settings App.  
    - Using UI Automator relies on the underlying support for Accessibility in the platform and therefore may help to encourage improved support for Accessible Android apps as developers refine their apps to make them testable by Ui Automator.  
    - We can test apps on several devices from one computer, through related changes to the Android build tools.
Simple, repeatable syntax for getting objects from the UI to interact with means you spend less time coding and more time constructing useful tests.  

Features of Testing Tools  

|                   | Android SDK | Monkey Talk | Eggplant  |  
| ----------------- | ----------- | ----------- | --------- |
| Install Required  | Yes | Yes | Yes |
| Knowledge of scripts required  | Yes | Yes | Yes |
| Access to sources  | Yes | Yes | No |
| List of features  | Yes | Yes | Yes |  

Results of Tool usability  

|                   | Android SDK | Monkey Talk | Eggplant  |
| ----------------- | ----------- | ----------- | --------- |
| Ease of Installation  | Difficult to install | Quite a few steps to install and building. In addition, it is required to connect MonkeyTalk Agents and MonkeyTalk IDE. We need to install the library on the source code to run scripts on MonkeyTalk IDE | Hard to install. EggPlant requires a specific VNC to be installed on the System Under Test (For example: VMLite VNC Server on Android, which is commercial tool and Vine VNC Server, which is produced by TestPlant). |
| User friendly interface  | Professional, but only frendly with all people are using eclipse software and known a little about javascript language | Not Professional, but simple to understand and use. | Very easy to understand. |
| Tutorial - How to use  | Hard to follow and easy to find. The document is very detail, which can help beginners to start learning without specialist | Easy to follow and easy to find the detailed documents | Easy to find. EggPlant provide tutorial by video, which easy to find on Youtube or Testplant training |
| Technical Support  | Very easy to find. Documentation, Tutorials, User Forums are professional and detailed.  | Easy to find. | Very easy to find. Documentation, Tutorials, User Forums are professional and detailed.  |  

Result of Debugging Help  

|                   | Android SDK | Monkey Talk | Eggplant  |  
| ----------------- | ----------- | ----------- | --------- |
| Ease of getting assistance when an error is encountered  | Yes | Not try | Not try |
| While recording scripts, the ease of using tool  | No issues | No issues | No issues |
| Document of error message  | it will show error message on command line and follow the way that we write code javascript | Not good, but enough information. Can exported errors message by HTML, XML file | Not try |  


Result of Requirement  

|                   | Android SDK | Monkey Talk | Eggplant  |  
| ----------------- | ----------- | ----------- | --------- |
| Programming Language  | Javascripts | Objective-C, Javascripts | SenseTalk |
| Commercial Licensing  | Free | Free | License use of it  very high. License for VNC servers |
| Types of testing environment  | Windows, Linux, Mac OSX, android | Windows GUI and MAC OS X | Linux, MAC OSX, Windows |  

 5. Limitation of the tool  
    Limitation of Testing Support Library  
    - Works only on Android version 4.1 or higher!  
    - You can't use source IDs when you get ui-object instances. That mean if an application structure changed on one layout you need to refactor your test (this problem can be solved by using tags for each ui-element) -(Test is based on Image-recognition (UI- recognition), therefore, once structure changed, new scripts needed to be made.)  
    - You can't get current activity or Instrumentation. That mean you are limited in development of your tests and not used many of android's api methods for your tests.  
    - Text based matching makes testing localized apps much harder than using the older Android Instrumentation which could easily share resource files with the app being tested.  
    - UI Automation cannot be used when the Accessibility features e.g. Explore-By-Touch is enabled on the device.  
    - Furthermore, on the reporting side of life, the lack of XML output is compounded by the lack of Eclipse integration for running the tests. You will spend a lot of time with the command line.