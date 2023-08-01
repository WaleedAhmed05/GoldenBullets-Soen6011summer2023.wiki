## Project Overview:
The project aims to develop a Career Service Portal that serves as a platform for employers and candidates to interact and manage their career-related activities. The system is built using GitHub workflows for Continuous Integration/Continuous Deployment (CI/CD) and is deployed on Heroku. The testing approach involves using Pytest and unit-test libraries to create unit tests that validate the data going into the database and verify the functionality of API routes.

### Testing Plan:
In this project, our testing efforts will be dedicated to thoroughly assessing the functionality and reliability of the Career Service Portal. The scope of testing encompasses both the back-end and front-end aspects of the application. Our primary focus will be on conducting rigorous unit tests to validate data integrity within the database and to ensure seamless functionality of API routes. Additionally, we will perform integration testing to examine the interactions between various components of the system.

### Testing Objectives and Goals:
The testing objectives for this project are multi-faceted and encompass key aspects critical to the success of the Career Service Portal. Our goals are as follows:

#### Functionality Verification:
Validate that all essential features and functionalities of the portal are working as expected. This includes ensuring that candidates can create and update their professional portfolios, while employers can post job openings successfully.

#### Data Integrity:
Verify the accuracy and consistency of data stored within the database. We will rigorously test data insertion, retrieval, and modification processes to avoid any potential data corruption issues.

#### API Testing:
Thoroughly assess the functionality and reliability of API routes to guarantee smooth communication between the front-end and back-end components.

#### Usability and User Experience:
Evaluate the user interface to ensure its intuitiveness and user-friendliness. The goal is to provide a seamless experience for both job seekers and employers throughout their interaction with the platform.

#### Performance and Scalability:
Assess the platform's performance under various load conditions to identify bottlenecks and ensure scalability to accommodate increasing user traffic.

#### CI/CD Integration Testing:
Validate the successful integration of the testing process within the CI/CD pipeline to ensure automated and continuous testing during build and deployment.


### Step by Step Process:

#### 1. Setting up the Job:
* The GitHub workflow is triggered whenever changes are pushed to the repository or a pull request is created.
* A job is set up on a Linux OS runner to handle the testing and deployment process.
* The repository is cloned onto the runner to ensure the latest codebase is available for testing.

#### 2. Installing Dependencies:
* The runner downloads and installs all the required libraries, tools, and dependencies needed to run the project.
* This ensures that the testing environment is properly configured and ready to execute the application.

#### 3. Running Unit Tests:
* Once the dependencies are installed, the GitHub workflow executes the unit tests using pytest and the unit test library.
* Unit tests cover various aspects of the application, including data validation, API routes, and core functionalities.
* The purpose of these tests is to identify any regressions or issues that may arise due to changes in the codebase.

#### 4. Testing Pull Requests:
* For each pull request created by developers, the GitHub workflow automatically triggers the testing process.
* The unit tests are executed on the changes introduced by the pull request to identify any conflicts or issues with existing functionalities.

#### 5. Test Results and Analysis:
* The GitHub workflow generates detailed test reports, highlighting the pass/fail status of each unit test.
* If any test fails, the development team is notified to address the issues before proceeding further.
* The test results help identify and rectify any bugs or unintended consequences of the code changes.

#### 6. Building and Integration with Heroku:
* If all unit tests pass successfully, the GitHub workflow proceeds to build the updated codebase.
* Once the build is complete, the updated application is integrated and deployed on the Heroku platform.
* This ensures that new features and updates are made available to end-users in a controlled and systematic manner.

#### 7. Continuous Integration/Continuous Deployment (CI/CD):
* The GitHub workflow follows the principles of CI/CD, where automated testing and deployment processes are seamlessly integrated.
* The CI/CD pipeline ensures that the code is continuously tested and deployed, reducing the risk of errors and improving the overall development efficiency.

By following this step-by-step procedure, the **Career Service Portal** project maintains a robust and efficient development process. The GitHub workflow ensures that each code change is thoroughly tested through unit tests and integration testing before being deployed on Heroku. This approach not only enhances the reliability and quality of the application but also enables the team to iterate quickly and deliver updates to users promptly.