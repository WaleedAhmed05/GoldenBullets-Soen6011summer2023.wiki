**User Acceptance tests**

## Test suite 1
### [Test suite of User Story 1: As a candidate, I want to browse available job posts on the website so that I can find potential jobs I might be interested in. ](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/87)

#### Test Case 1: Verify that the job posts page is accessible

    Description: Ensure that candidates can access the page displaying available job posts.
    Steps:
       1.1 Navigate to the website's home page.
       1.2 Click on the "Job Posts" or "Browse Jobs" link/button.
    Expected Result: The page with a list of job posts should be displayed.

#### Test Case 2: Verify that job posts are displayed correctly

    Description: Ensure that job posts are correctly listed with relevant information.
    Steps:
        2.1 Navigate to the job posts page.
        2.2 Check if each job post contains details such as job title, company name, location, and posted date.
    Expected Result: Each job post should display the necessary information clearly.
    
#### Test Case 3: Verify that job posts can be filtered

    Description: Ensure that candidates can filter job posts based on different criteria.
    Steps:
        3.1 Navigate to the job posts page.
        3.2 Apply various filters, such as location, job type, or category.
    Expected Result: The job posts displayed should match the applied filters.
    
#### Test Case 4: Verify that candidates can view job details

    Description: Ensure that candidates can view the full details of a specific job post.
    Steps:
        4.1 Navigate to the job posts page.
        4.2 Click on a specific job post from the list.
    Expected Result: The detailed job description and application process should be displayed.

## Test suite 2
### [Test suite of User Story 2: As an employer, I want to create and manage job postings so that I can get applications from interested candidates ](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/88)

#### Test Case 1: Verify that the employer can create a new job post

        Description: Test the process of creating a new job post by an employer.
        Steps:
            1.1 Log in to the employer account.
            1.2 Navigate to the "Create New Job Post" section/page.
            1.3 Fill in the required job details and submit the form.
        Expected Result: The new job post should be successfully created and visible on the job posts page.

#### Test Case 2: Verify that the employer can edit a job post

        Description: Test the ability of the employer to edit an existing job post.
        Steps:
            2.1 Log in to the employer account.
            2.2 Navigate to the "Manage Job Posts" or "Edit Job Post" section/page.
            2.3 Select a job post to edit and make necessary changes.
            2.4 Save the changes.
        Expected Result: The changes should be successfully saved and reflected in the job post details.

#### Test Case 3: Verify that the employer can close a job post

        Description: Test the process of closing a job post when it is no longer open for applications.
        Steps:
            3.1 Log in to the employer account.
            3.2 Navigate to the "Manage Job Posts" or "Edit Job Post" section/page.
            3.3 Select a job post to close.
            3.4 Mark the job post as closed or set an end date.
        Expected Result: The job post should be marked as closed and no longer visible to candidates.

#### Test Case 4: Verify that the employer can receive candidate applications

        Description: Test the process of receiving candidate applications for a job post.
        Steps:
            4.1 Log in to the employer account.
            4.2 Navigate to the "Applications" or "Candidates" section.
            4.3 Check for received applications related to a specific job post.
        Expected Result: The employer should see the list of candidates who have applied for the job.

## Test suite 3
### [Test suite of User story 3: As a candidate, I want to apply to job postings and be notified if I am selected so that I can track my application status. ](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/94)

**Test Suite for Task 3.1: Design the application form for candidates to submit their job applications**

#### Test Case 1: Verify that the application form is accessible to candidates

        Description: Ensure that candidates can access the application form to submit their job applications.
            Steps:
                1.1 Navigate to the job application section of the website.
                1.2 Check if the application form is displayed.
            Expected Result: The application form should be accessible to candidates.

#### Test Case 2: Verify that the application form fields are appropriate

        Description: Ensure that the application form contains the necessary fields for candidates to provide relevant information.
            Steps:
                2.1 Access the application form.
                2.2 Check for fields like name, contact information, resume upload, cover letter, etc.
            Expected Result: The application form should have relevant and appropriately labeled fields.

**Test Suite for Task 3.2: Implement an API endpoint to receive and process job applications**

#### Test Case 3: Verify that the API endpoint is functional
        
        Description: Test the API endpoint designed to receive job applications from candidates.
            Steps:
                3.1 Send a sample job application request to the API endpoint.
                3.2 Check the response status code and any error messages.
            Expected Result: The API should respond with a success status code, indicating successful application submission.

**Test Suite for Task 3.3: Store the submitted job applications in a database**

#### Test Case 4: Verify that job applications are stored in the database

        Description: Check that the job applications submitted by candidates are successfully stored in the database.
            Steps:
                4.1 Submit a job application through the application form.
                4.2 Verify the database records to ensure the application details are stored.
            Expected Result: The job application details should be correctly saved in the database.

**Test Suite for Task 3.4: Build a notification system to notify candidates about their application status**

#### Test Case 5: Verify that candidates receive notifications for application status

        Description: Test the notification system to ensure candidates are notified about their application status.
            Steps:
                5.1 Submit a job application.
                5.2 Check if the candidate receives a notification when their application status changes (selected or rejected).
            Expected Result: Candidates should receive timely notifications about their application status changes.

**Test Suite for Task 3.5: Implement an API endpoint to track application status**

#### Test Case 6: Verify that the API endpoint for tracking application status is functional
        
        Description: Test the API endpoint designed to provide application status information to candidates.
            Steps:
                6.1 Send a request to the API endpoint to retrieve application status.
                6.2 Check the response status code and any relevant information.
            Expected Result: The API should respond with the application status for the given candidate.

**Test Suite for Task 3.6: Develop a user interface for candidates to view and track their application status**

#### Test Case 7: Verify that candidates can access the application status interface

        Description: Ensure that candidates can access the user interface to view and track their application status.
            Steps:
                7.1 Navigate to the candidate dashboard or application status page.
                7.2 Check if the application status interface is accessible.
            Expected Result: Candidates should be able to access the application status interface.

#### Test Case 8: Verify that the application status is displayed accurately

        Description: Check that the application status shown in the interface matches the actual status.
            Steps:
                8.1 Access the application status interface.
                8.2 Verify that the displayed status matches the status recorded in the database.
            Expected Result: The application status displayed to the candidate should be accurate.

## Test suite 4
### [Test suite of User story 7: As an employer, I want to be notified when there is a new application for my job posting so that I can review and evaluate their applications promptly ](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/95)

**Test Suite for Task 7.1: Implement notification system for new job applications**

#### Test Case 1: Verify that the notification system is functional

        Description: Test the notification system to ensure it can send notifications to employers when a new job application is received.
            Steps:
                1.1 Simulate a new job application submission.
                1.2 Check if the employer receives a notification for the new application.
            Expected Result: The employer should receive a notification indicating a new application.

#### Test Case 2: Verify that the notification content is accurate

        Description: Check that the notification content provides relevant information about the new job application.
            Steps:
                2.1 Submit a new job application.
                2.2 Examine the notification received by the employer.
            Expected Result: The notification should contain details such as candidate name, job title, and application date.

#### Test Case 3: Verify that notifications are delivered promptly

        Description: Ensure that notifications for new job applications are delivered to employers promptly.
            Steps:
                3.1 Submit multiple new job applications at different times.
                3.2 Monitor the delivery of notifications to employers.
            Expected Result: Employers should receive notifications in a timely manner after each new job application is submitted.

**Test Suite for Task 7.2: Integrate notification system with job posting and application processes**

#### Test Case 4: Verify integration between job posting and notification system

        Description: Test that the notification system is triggered when a candidate submits a new job application.
            Steps:
                4.1 Submit a new job application as a candidate.
                4.2 Confirm that the notification system is triggered and notifies the employer about the new application.
            Expected Result: The employer should receive a notification when a new job application is submitted.

## Test suite 5
### [Test suite of User story 4: As a candidate, I want to create and manage my profile so that I can present my academic and work experiences to potential employers](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/121)

#### Test Case 1: Verify that the job posts page is accessible

        Description: Test if the system can upload the candidate's profile when the profile to the candidate
            Steps:
                1.1 Simulate a new profile submission.
                1.2 Check if the system can get an uploaded profile for the assigned candidate.
            Expected Result: The candidate should see his/her profile uploaded.
### Test Case 2: Verify that the profile uploading function can update the profile

        Description: Test if the system can get an updated version of candidate's profile when uploading a new version of the profile
            Steps:
                2.1 Simulate a new profile submission on a candidate with an existing profile.
                2.2 Check if the system can get an uploaded profile for the assigned candidate.
            Expected Result: The candidate should see his/her profile updated.       

### Test Case 3: Verify if the get profile function is working given a specific candidate ID

        Description: Test if the system can get a candidate's profile when providing the candidate ID
            Steps:
                3.1 Simulate a getProfile call on a candidate with an assigned ID.
                3.2 Check if the system can provide the same profile information as the assigned ID's.
            Expected Result: The system should return a candidate profile information corresponding to the candidate who has that specific ID.

## Test suite 6
### [Test suite of User story 6: As an administrator, I want to be able to view and manage all data (users, postings, applications) on the system so that I can quickly resolve any issues/questions from the users](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/57)

**Test Suite for Task 6.1: Admin operating on user data functionality**
#### Test Case 1: Implement user data management functionality

        Description: Test if an admin can create, edit or delete the user data
            Steps:
                1.1 Simulate a admin and access the database api
                1.2 Create new user(employer/candidate), update the user information, delete the user
            Expected Result: The admin is able to create, update and delete user information, and the database shows correct updated results.

**Test Suite for Task 6.2: Admin operating on jobpost data functionality**

#### Test Case 1: Implement user jobpost management functionality

        Description: Test if an admin can create, edit or delete the job post data
            Steps:
                1.1 Simulate a admin and access the database api
                1.2 Create new jobpost, update the information, delete the jobpost
            Expected Result: The admin is able to create, update and delete job post information, and the database shows correct updated results.

**Test Suite for Task 6.3: Admin operating on jobapplication data functionality**

#### Test Case 1: implement user jobapplication management functionality

        Description: Test if an admin can create, edit or delete the job application data
            Steps:
                1.1 Simulate a admin and access the database api
                1.2 Create new job application, update the information, delete the job application
            Expected Result: The admin is able to create, update and delete job application information, and the database shows correct updated results.

## Test suite 7
### [Test suite of User story 5: As a user, I want to sign up and login using my Google account](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/50)

**Test Suite for Task 5.1: Add OAuth backend handler**
#### Test Case 1: log in as an employer

        Description: Test when users want to log in the app as an employer
            Steps:
                1.1 Simulate a new user
                1.2 Simulate when the new user wants to register as the employer
            Expected Result: The user successfully registered as an employer

#### Test Case 2: log in as a candidate

        Description: Test when users want to log in the app as a candidate
            Steps:
                2.1 Simulate a new user
                2.2 Simulate when the new user wants to register as a candidate
            Expected Result: The user successfully registered as a candidate
#### Test Case 3: log in without a role

        Description: Test when users want to log in the app as a candidate
            Steps: 
                3.1 Simulate a new user
                3.2 Simulate when the new user wants to access the main page without a specific role
            Expected Result: The user is redirected to an error page and needs to select a role.


## Test suite 8
### [Test suite of User story 9: As a candidate, I want to filter job postings based on various criteria like location, industry, or job title so that I can better find the jobs matching my needs.](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/64)

**Test Suite for Task 9.2: implement backend logic for filtering jobposting**
#### Test Case 1: test filtering by industries

        Description: Test if a candidate can find desired job by filtering the industry
            Steps:
                1.1 Simulate a new candidate
                1.2 Use the filtering method to find desired industry
            Expected Result: The candidate is able to find jobs he wants based on the filtering industry result.

#### Test Case 2: test filtering by job type

        Description: Test if a candidate can find desired job by filtering the job type
            Steps:
                2.1 Simulate a new candidate
                2.2 Use the filtering method to find desired job type
            Expected Result: The candidate is able to find jobs he wants based on the filtering job type.

**Test Suite for Task 9.3: handle backend logic to save job postings**
#### Test Case 1: candidate find desired job, want to save it for later application

        Description: Test if a candidate can save the job posting, and access it later
            Steps:
                1.1 Simulate a new candidate
                1.2 Candidate find a desired job and saved the job posting
                1.3 Candidate access the job based on the saved job posting in the system
            Expected Result: The Candidate is able to access the job posting based on the saved job posting in the system

#### Test Case 2: candidate find desired job, save it for later application but later want to unsave it

        Description: Test if a candidate can save the job posting, and access it later
            Steps:
                2.1 Simulate a new candidate
                2.2 Candidate find a desired job and saved the job posting
                2.3 Candidate unsaved the job posting
            Expected Result: The jobPosting gets deleted from the saved jobs and the candidate won't be able to see it anymore.

## Test suite 9
### [Test suite of User story 8: As an employer, I want to send invitations to potential candidates so that I can schedule their interviews.](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/124)

**Test Suite for Task 8.2: implement backend logic for sending interview invitation**
#### Test Case 1: implement backend logic for sending interview invitation, assuming haven't send invitation yet

        Description: Test if a employer can send job invitations to a candidate, whom he has never sent invitations before
            Steps:
                1.1 Simulate a new employer, a new candidate, and manually create a job_id
                1.2 Check if the employer can send job invitations to the candidate with the job_id and the candidate id.
            Expected Result: The employer is able to send job invitation to the assigned candidate.

**Test Suite for Task 8.3: handle notification and updates**
#### Test Case 2: employer has send job_interview to a candidate, the candidate needs to check his/her notification

        Description: Test if a candidate can receive notification if an employer send it to him/her
            Steps:
                2.1 Simulate an employer sending a job_interview to an existing candidate  
                2.2 Check if the Candidate can receive the job_interview from the employer
            Expected Result: The Candidate can receive notification of a job_interview in short time


## Test suite 10
### [Test suite of User story 11 : As a employer, I want to browse the candidates with appropriate skills based on their portfolios (they need not necessarily have applied for the job post) so that I can proactively identify potential candidates. ](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/129)

**Test Suite for Task 11.2: implement backend logic for searching and filtering candidate profiles**
#### Test Case 1: The employer wants to find potential candidate profiles by searching and filtering

        Description: Test if an employer can successfully find potential candidates by filtering and searching criterias
            Steps:
                1.1 Simulate a new employer
                1.2 add filtering and searching criteria
            Expected Result: The employer is able to find profiles of potential candidates.

#### Test Case 2: The employer fails to find potential candidate profiles by searching and filtering

        Description: Test if an employer fails to find potential candidates by filtering and searching criteria, what will happen
            Steps:
                2.1 Simulate a new employer
                2.2 add filtering and searching criteria
            Expected Result: The employer finds an empty list of potential candidate profile
**Test Suite for Task 11.4: shortlist potential candidates**

Test Case 1: The employer wants to shortlist candidate and later come back to view his profile

        Description: Test if an employer can successfully save the candidate info and come back to review the profile
            Steps:
                1.1 Simulate a new employer
                1.2 save some candidate's info and exit
                1.3 relog in and find saved candidate profile
            Expected Result: The employer is able to find profiles of potential candidates after he saved it

Test Case 2: The employer unshortlist the candidate's profile

        Description: Test if an employer can cancel shortlisting the candidate's profile
            Steps:
                2.1 Simulate a new employer
                2.2 save some candidate's info and exit
                2.3 relog in, unsaved the candidate's profile and exit
                2.4 log in again and check if he can see the candidate's profile in his list
            Expected Result: The employer unable to see the candidate's profile after unsaving it

**Test Suite for Task 11.5: invite candidates to apply job posts**

Test Case 1: The employer wants to invite potential candidate to apply for his job

        Description: Test if an employer can successfully invite the candidate to apply for the job
            Steps:
                1.1 Simulate a new employer
                1.2 filtering and checking candidates' info
                1.3 find some potential candidates and invite them to apply for the job
            Expected Result: The employer is able to find profiles of potential candidates after he invite those candidates to apply for the jobs


