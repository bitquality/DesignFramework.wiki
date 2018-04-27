**Welcome to the DesignFramework wiki!**

Design a framework that supports Web(Selenium) and Mobile(Appium) for playback.

Test Data : Excel/XML/JSON/DataBase

Test Data Generation: Use APIs and simulate the test data

Test Scripts: Should support parallel execution

Test Cases: JIRA/ALM two popular test management tools

Test Results: Again same source JIRA/ALM

**Mapping between Manual Tests vs Automation Scripts**:

The biggest problem is to map the test scripts to JIRA/ALM tests.

Have a single script mapping to the test ?

Or have a single script mapping to the single step in test ?

Add Page Object Model and map the methods to test cases. Let the manual test pick the method it needs to run.

Leave the common test data to configuration and do not hard code for a single step.

DataDriven test should have its data attached to it in the JIRA/ALM or a reference from an excel or Xml which is on a shared location. Have the test case number or login user or both of them to find the mapping between data and test case.