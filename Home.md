#Welcome to the Testing Support Library wiki!  

Note: This document assumes you are using Android Studio and familiar with Java, JUnit, good at Android, and have quality control (QC) and quality assurance (QA) skills  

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


Google has already support offical testing library called "Testing Support Library". This library allow you to programmatically simulate user actions and test complex intra-app user interactions. With this library, you typically create many types of automated UI tests (such as UI Tests that span a single app and span multiple apps).  
The Android Testing Support Library provides an extensive framework for testing Android apps. This library provides a set of APIs that allow you to quickly build and run test code for your apps, including JUnit 4 and functional user interface (UI) tests. You can run tests created using these APIs from the Android Studio IDE or from the command line. The Android Testing Support library is available through the Android SDK Manager.  
The Android Testing Support Library includes the following test automation tools:

 - AndroidJUnitRunner: JUnit 4-compatible test runner for Android  
 - Espresso: UI testing framework; suitable for functional UI testing within an app  
 - UI Automator: UI testing framework; suitable for cross-app functional UI testing across system and installed apps  

###Setup Testing Support Library  
The Android Testing Support Library package is included with the latest version of the Android Support Repository, which you can obtain as a supplemental download through the Android SDK Manager.  
To download the Android Support Repository through the SDK Manager:  
 - Start the Android SDK Manager.  
 - In the SDK Manager window, scroll to the end of the Packages list, find the Extras folder and, if necessary, expand to show its contents.  
 - Select the Android Support Repository item.  
 - Click the Install packages... button.  
After downloading, the tool installs the Support Repository files to your existing Android SDK directory. The library files are located in the following subdirectory of your SDK: <sdk>/extras/android/m2repository directory.  
The Android Testing Support Library classes are located under the `android.support.test package`.  
To use the Android Testing Support Library in your Gradle project, add these dependencies in your build.gradle file:  
````java
dependencies {
 androidTestCompile 'com.android.support.test:runner:0.3'
 // Set this dependency to use JUnit 4 rules
 androidTestCompile 'com.android.support.test:rules:0.3'
 // Set this dependency to build and run Espresso tests
 androidTestCompile 'com.android.support.test.espresso:espresso-core:2.2'
 // Set this dependency to build and run UI Automator tests
 androidTestCompile 'com.android.support.test.uiautomator:uiautomator-v18:2.1.1'
}
````
To set AndroidJUnitRunner as the default test instrumentation runner in your Gradle project, specify this dependency in your build.gradle file:  
````java
android {
 defaultConfig {
   testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner"
  }
}
````  

###AndroidJUnitRunner  
The AndroidJUnitRunner class is a JUnit test runner that lets you run JUnit 3 or JUnit 4-style test classes on Android devices, including those using the Espresso and UI Automator testing frameworks. The test runner handles loading your test package and the app under test to a device, running your tests, and reporting test results. This class replaces the InstrumentationTestRunner class, which only supports JUnit 3 tests.  
The key features of this test runner include:  
 - JUnit support  
 - Access to instrumentation information  
 - Test filtering  
 - Test sharding  
Requires Android 2.2 (API level 8) or higher.  

Note: The test runner is compatible with JUnit 3 and JUnit 4 (up to JUnit 4.10) tests. However, you should avoid mixing JUnit 3 and and JUnit 4 test code in the same package, as this might cause unexpected results. If you are creating an instrumented JUnit 4 test class to run on a device or emulator, your test class must be prefixed with the @RunWith(AndroidJUnit4.class) annotation.  
Example: The following code snippet shows how you might write an instrumented JUnit 4 test to validate that the add operation in the CalculatorActivity class works correctly:  
````
import android.support.test.runner.AndroidJUnit4;
import android.support.test.runner.AndroidJUnitRunner;
import android.test.ActivityInstrumentationTestCase2;

@RunWith(AndroidJUnit4.class)
public class CalculatorInstrumentationTest
        extends ActivityInstrumentationTestCase2<CalculatorActivity> {

    @Before
    public void setUp() throws Exception {
        super.setUp();

        // Injecting the Instrumentation instance is required
        // for your test to run with AndroidJUnitRunner.
        injectInstrumentation(InstrumentationRegistry.getInstrumentation());
        mActivity = getActivity();
    }

    @Test
    public void typeOperandsAndPerformAddOperation() {
        // Call the CalculatorActivity add() method and pass in some operand values, then
        // check that the expected value is returned.
    }

    @After
    public void tearDown() throws Exception {
        super.tearDown();
    }
}
````  
####Access to instrumentation information  

You can use the InstrumentationRegistry class to access information related to your test run. This class includes the Instrumentation object, target app Context object, test app Context object, and the command line arguments passed into your test. This data is useful when you are writing tests using the UI Automator framework or when writing tests that have dependencies on the Instrumentation or Context objects.  

#####Test filtering  
You can use annotations to configure the test run. This feature minimizes the need to add boilerplate and conditional code in your tests. The test runner also supports Android-specific annotations, including:  
 - @RequiresDevice: Specifies that the test should run only on physical devices, not on emulators.  
 - @SdkSupress: Suppresses the test from running on a lower Android API level than the given level. For example, to suppress tests on all API levels lower than 18 from running, use the annotation @SDKSupress(minSdkVersion=18).  
 - @SmallTest, @MediumTest, and @LargeTest: Classify how long a test should take to run, and consequently, how frequently you can run the test.  

#####Test sharding  
The test runner supports splitting a single test suite into multiple shards, so you can easily run tests belonging to the same shard together as a group, under the same Instrumentation instance. Each shard is identified by an index number. When running tests, use the -e numShards option to specify the number of separate shards to create and the -e shardIndex option to specify which shard to run.  
For example, to split the test suite into 10 shards and run only the tests grouped in the second shard, use the following command:  
` adb shell am instrument -w -e numShards 10 -e shardIndex 2 `  

###Espresso (Requires Android 2.2 (API level 8) or higher).    
The Espresso testing framework provides a set of APIs to build UI tests to test user flows within an app. These APIs let you write automated UI tests that are concise and that run reliably. Espresso is well-suited for writing white box-style automated tests, where the test code utilizes implementation code details from the app under test.  
The key features of the Espresso testing framework include:  
Flexible APIs for view and adapter matching in target apps. For more information, see View matching.  
An extensive set of action APIs to automate UI interactions. For more information, see Action APIs.  
UI thread synchronization to improve test reliability. For more information, see UI thread synchronization.  

###UI Automator  