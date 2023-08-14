## Introduction
This page is dedicated to providing a cohesive and transparent view of our project's development process by linking user stories with their corresponding acceptance tests. Each user story encapsulates a particular requirement or feature of the project, and its fulfillment is validated through specific acceptance tests. 

To aid in understanding, short video demonstrations (in GIF format) and screenshots are included for each user story, offering a visual representation of how these elements function within the project. This approach ensures that stakeholders, whether they are team members, contributors, or end-users, can gain a clear and comprehensive insight into the project's functionality and the steps taken to ensure quality and alignment with requirements.

Please navigate through the sections below to explore the user stories, acceptance tests, videos, and screenshots that illustrate various aspects of our project.


## Core Features  
> :information_source: **Detailed Information:** For an in-depth look at **core user story**:star: details, including description, risk, priority, points, tasks, and task points, and links to their related issues, please [refer to this link: _core features_](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/wiki/User-stories#core-features).



1. [As a candidate, I want to browse available job posts on the website so that I can find potential jobs I might be interested in.](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/15)
   - Acceptance test :  [Test suite 1 for User Story 1](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/wiki/Acceptance-Tests#test-suite-1)
 
:clapper: **Log in as Candidate, browse the jobs, see the detail of the jobs and the companies** 


![user-story-1](https://github.com/Nastaran-Naseri/addingFrontMine/blob/master/browse%20job-size%20reduced.gif?raw=true)



2. [As an employer, I want to create and manage job postings so that I can get applications from interested candidates.](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/32)
   - Acceptance test :  [Test suite 2 for User Story 2](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/wiki/Acceptance-Tests#test-suite-2)
<br>

:clapper: :one: **Log in as Employer** 


![user-story-2-1](https://github.com/Nastaran-Naseri/addingFrontMine/blob/master/loginemployee-downsized.gif?raw=true)

:clapper: :two: **Create or edit job posting**


![user-story-2-2](https://github.com/Nastaran-Naseri/addingFrontMine/blob/master/postedit%20a%20job.gif?raw=true)

:clapper: :three: **Edit the company details** 


![user-story-2-3](https://github.com/Nastaran-Naseri/addingFrontMine/blob/master/edit%20company%20detail.gif?raw=true)



3. [As a candidate, I want to apply to job postings and be notified if I am selected so that I can track my application status.](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/33)
   - Acceptance test :  [Test suite 3 for User Story 3](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/wiki/Acceptance-Tests#test-suite-3)

:clapper: 
- **candidate browse he jobs, select a job to apply for it, will fill out the application form which is filled their profile info and they could edit it as well, while the candidate send the application could track the status and will see it is pending** 
- **Employer will receive notification for the new application with the details and could mark it as read, then could accept/reject/ask for interview; here the employer reject the application; the candidate would receive notification and could see the new status for their application.** 


![user-story-3](https://github.com/Nastaran-Naseri/addingFrontMine/blob/master/user%20story%203.gif?raw=true)



4. [As a candidate, I want to create and manage my profile so that I can present my academic and work experiences to potential employers.](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/22)
   - Acceptance test :  [Test suite 5 for User Story 4](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/wiki/Acceptance-Tests#test-suite-5)

 
:clapper: **As a candidate update my profile, the employer would see the candidates and the profiles and will see the latest version of the profile** 


![user-story-4](https://github.com/Nastaran-Naseri/addingFrontMine/blob/master/userstory%204.gif?raw=true)


## Basic Features
> :information_source: **Detailed Information:** For an in-depth look at **basic user story**:star: details, including description, risk, priority, points, tasks, and task points, and links to their related issues, please [refer to this link: _basic features_](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/wiki/User-stories#basic-features).

1. [As a candidate/employer/administrator, I want to sign up and login using my Google account so that I do not have to manage another set of username/password for this website.](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/50)
   - Acceptance test :  [Test suite 7 for User Story 5](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/wiki/Acceptance-Tests#test-suite-7)


:clapper:  **Log in as the candidate with google account works successfully**

![user-story-5](https://github.com/Nastaran-Naseri/addingFrontMine/blob/master/login%20google%20acoount-downsized.gif?raw=true)


2. [As an administrator, I want to be able to view and manage all data (users, postings, applications) on the system so that I can quickly resolve any issues/questions from the users.](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/57)
    - Acceptance test :  [Test suite 6 for User Story 6](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/wiki/Acceptance-Tests#test-suite-6)


:clapper:

![user-story-6](https://github.com/Nastaran-Naseri/addingFrontMine/blob/master/adminflask.gif?raw=true)

## Additional Features
> :information_source: **Detailed Information:** For an in-depth look at **additional user story**:star: details, including description, risk, priority, points, tasks, and task points, and links to their related issues, please [refer to this link: _additional features_](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/wiki/User-stories#additional-features).


2. [As an employer, I want to send invitations to potential candidates so that I can schedule their interviews.](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/105)
     - Acceptance test :  [Test suite 9 for User Story 8](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/wiki/Acceptance-Tests#test-suite-9)
  

:clapper:
 - **Employer can see the applied application for the posted jobs and the candidates profile and CV, they could accept/reject/ask for interview; with asking for interview they will fill out the invitation form (date, time, and location)**
- **Candidate could see the application status and the invitation notification with the details (date, time, and location of the interview)**

![user-story-8](https://github.com/Nastaran-Naseri/addingFrontMine/blob/master/askinterview.gif?raw=true)




3. [As a candidate, I want to filter job postings based on various criteria like location, industry, or job title so that I can better find the jobs matching my needs.](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/64)
     - Acceptance test :  [Test suite 8 for User Story 9](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/wiki/Acceptance-Tests#test-suite-8)

:clapper: :one: **Candidate can browse the jobs based on location (e.g. NYC), title and description (e.g. software), type: full time, part time, contract, or internship (e.g. part time), or the industry (e.g. Computer)**

![user-story-9-1](https://github.com/Nastaran-Naseri/addingFrontMine/blob/master/candidate%20search%201.gif?raw=true)



:clapper: 2️⃣ : **Candidate can save the interested jobs in their saved jobs list and un-save them**

![user-story-9-2](https://github.com/Nastaran-Naseri/addingFrontMine/blob/master/candidate%20saved%202.gif?raw=true)


4. [As a employer, I want to browse the candidates with appropriate skills based on their portfolios (they need not necessarily have applied for the job post) so that I can proactively identify potential candidates.](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/67)
     - Acceptance test :  [Test suite 10 for User Story 11](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/wiki/Acceptance-Tests#test-suite-10)  


:clapper: :one: **Employer can browse all the candidates (e.g by their names: john) or their Skills (e.g PHP or REACT)**

![user-story-11-1](https://github.com/Nastaran-Naseri/addingFrontMine/blob/master/employer%20search1.gif?raw=true)


:clapper: :two: **Employer can bookmark the candidates and add them to the bookmarked candidates list or remove the bookmark**

![user-story-11-2](https://github.com/Nastaran-Naseri/addingFrontMine/blob/master/employer%20bookmark2.gif?raw=true)


:clapper: :three: **Employer can invite the potential candidates to apply for a job an the candidate will receive a notification with an appropriate message for this invitation**

![user-story-11-3](https://github.com/Nastaran-Naseri/addingFrontMine/blob/master/employer%20invite%203.gif?raw=true)

 
## Tests

To ensure the reliability and correctness of our project's functionality, a comprehensive suite of unit tests has been developed and executed. A video demonstrating the successful passing of these unit tests can be viewed below. <br>

:clapper: **Test**


![unit-tests](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/blob/main/UI-Screenshots/unit-tests.gif?raw=true)



:clapper: **Test Front-End**

![test-front](https://github.com/Nastaran-Naseri/addingFrontMine/blob/master/test%20front.gif?raw=true)

