**User stories should follow this template:** _"As a [type of user], I want [an action] so that [a benefit/a value]"_

## Core Features

1. [As a candidate, I want to browse available job posts on the website so that I can find potential jobs I might be interested in.](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/15)
  
   - Description: This user story focuses on providing candidates with the ability to browse and search for job posts on the website.
   - Points: 15
   - Risks: Potential risks include performance issues with loading a large number of job posts or challenges in implementing efficient search functionality.
   - Priority: High
 
   - [Task 1.1: Create a database schema for storing job posts](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/16)
     - Points: 2
     - Designing the database schema to store job post information, It requires considering the necessary fields, relationships, and data organization.

   - [Task 1.2: Implement an API endpoint for fetching all job posts](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/17)
     - Points: 3
     - Developing an API endpoint to retrieve all job posts from the database. It requires integrating with the database and providing the necessary data to the frontend.

   - [Task 1.3: Build the UI for the job browsing page](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/18)
     - Points: 2
     - Designing and implementing the user interface for the job browsing page. It includes displaying job posts, filtering options, and providing a seamless browsing experience for candidates.

   - [Task 1.4: Implement an API endpoint for fetching individual job posts](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/19)
     - Points: 2
     - Developing an API endpoint to retrieve individual job posts based on specific criteria. It requires querying the database and providing the necessary data to the frontend.

   - [Task 1.5: Build the UI for individual job posts](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/20)
     - Points: 3
     - Designing and implementing the user interface for individual job posts. It requires displaying detailed job information, application options, and a user-friendly layout.

   - [Task 1.6: Integrate the backend API with the frontend interface](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/21)
     - Points: 3
     - Integrating the backend API with the frontend interface to ensure smooth communication and data retrieval. It requires handling API requests and responses effectively.

2. [As an employer, I want to create and manage job postings so that I can get applications from interested candidates.](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/32)

   - Description: This user story involves enabling employers to create and manage job postings on the platform.
   - Points: 12
   - Risks: Risks may include challenges in implementing a user-friendly job posting form or potential security vulnerabilities in handling job posting data.
   - Priority: Medium

   - [Task 2.1: Design the UI of job posting form](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/27)
     - Points: 2
     - Designing the user interface for the job posting form. It requires considering the input fields, validation, and overall user experience.

   - [Task 2.2: Develop the backend logic for job posting functionality](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/28)
     - Points: 3
     - Developing the server-side logic to handle job posting functionality. It requires integrating with the database, managing authentication, and implementing the necessary business logic.

   - [Task 2.3: Create the UI for employers to view and manage their posted jobs](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/29)
     - Points: 3
     - Designing the user interface for employers to view and manage the job postings they have created. It requires considering the navigation, filtering, and presentation of job postings.

   - [Task 2.4: Develop application tracking](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/30)
     - Points: 2
     - Developing the functionality to track job applications received from candidates. It may include creating a dashboard or interface for employers to monitor application progress.

   - [Task 2.5: Implement a notification system to inform employers about new applications or updates on their job postings](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/31)
     - Points: 2
     - Implementing a notification system that sends updates to employers regarding new applications or changes to their job postings. It helps employers stay informed about candidate activities.


3. [As a candidate, I want to apply to job postings and be notified if I am selected so that I can track my application status.](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/33)

   - Description: This user story focuses on allowing candidates to apply to job postings and receive notifications about their application status.
   - Points: 15
   - Risks: Risks may include difficulties in implementing an efficient application submission process or potential issues with integrating notification systems.
   - Priority: High

   - [Task 3.1: Design the application form for candidates to submit their job applications](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/34)
     - Points: 2
     - Designing the user interface for the job application form. It is relatively straightforward and doesn't require significant effort or complexity.

   - [Task 3.2: Implement an API endpoint to receive and process job applications](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/35)
     - Points: 3
     - Developing the backend logic to handle incoming job applications. It requires integrating the API endpoint with the existing system and processing the data sent by candidates.

   - [Task 3.3: Store the submitted job applications in a database](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/36)
     - Points: 3
     - Setting up the database schema and implementing the necessary logic to store the job applications securely. It requires attention to data integrity and database management.

   - [Task 3.4: Build a notification system to notify candidates about their application status](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/37)
     - Points: 2
     - Implementing a notification system that sends updates to candidates regarding their application status. It involves integrating with notification services or building a custom solution.

   - [Task 3.5: Implement an API endpoint to track application status](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/38)
     - Points: 2
     - Developing an API endpoint that allows candidates to track the status of their job applications. It requires querying the database and providing the necessary information to the candidates.

   - [Task 3.6: Develop a user interface for candidates to view and track their application status](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/39)
     - Points: 3
     - Creating a user-friendly interface for candidates to view and track the status of their job applications. It requires designing and implementing UI components and integrating with the backend API.


4. [As a candidate, I want to create and manage my profile so that I can present my academic and work experiences to potential employers.](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/22)

   - Description: This user story involves providing candidates with the ability to create and manage their profiles, showcasing their academic and work experiences.
   - Points: 10
   - Risks: Risks may include challenges in designing a user-friendly profile creation form or potential privacy concerns in handling profile data.
   - Priority: Medium

   - [Task 4.1: Create a database schema for storing profile information](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/23)
     - Points: 2
     - Designing the database schema to store candidate profile information. It requires considering the necessary fields, relationships, and data organization.

   - [Task 4.2: Implement Candidate profile management functionality](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/24)
     - Points: 3
     - Developing the database function or logic to handle profile information editing. It ensures that candidates can update their profile details securely and efficiently.

   - [Task 4.3: Implement an API endpoint for fetching potential employers](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/25)
     - Points: 2
     - Developing an API endpoint that allows candidates to fetch information about potential employers. It requires integrating with relevant data sources and providing the necessary information to candidates.

   - [Task 4.4: Implement a UI to fetch the profile from the database and present it to assigned employers](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/26)
     - Points: 3
     - Developing the user interface to display candidate profiles to assigned employers. It requires fetching the relevant profile data from the database and presenting it in a visually appealing manner.



## Basic Features
1. [As a candidate/employer/administrator, I want to sign up and login using my Google account so that I do not have to manage another set of username/password for this website.](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/50)
   - Description: This user story focuses on enabling users to sign up and log in using their Google accounts, providing a convenient and secure authentication method.
   - Points: 5
   - Risks: Potential risks include challenges in implementing the Google Sign-In API, handling user data synchronization, ensuring secure authentication, and achieving a seamless user experience during the sign-in process.
   - Priority: High

   - [Task 5.1: Add OAuth backend handlers](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/51)
     - Points: 2
     - Adding the necessary backend handlers to handle the OAuth authentication flow with Google.

   - [Task 5.2: Create frontend for OAuth login ](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/52)
     - Points: 3
     - Creating the frontend components and user interface for the OAuth login feature, allowing users to initiate the sign-in process and authenticate with their Google accounts.

2. [As an administrator, I want to be able to view and manage all data (users, postings, applications) on the system so that I can quickly resolve any issues/questions from the users.](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/57)
   - Description: This user story focuses on providing administrators with the ability to access and manage all data on the system, including user information, job postings, and job applications.
   - Points: 8
   - Risks: Potential risks include implementing secure access control mechanisms to ensure data confidentiality, handling large volumes of data efficiently, and implementing a user-friendly interface for data management. 
   - Priority: Medium

   - [Task 6.1: Implement user data management functionality ](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/58)
     - Points: 3
     - Developing the necessary backend logic and database queries to manage user data, including viewing, updating, and deleting user information.

   - [Task 6.2: Implement job posting management functionality](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/59)
     - Points: 3 
     - Implementing the backend logic and database queries to manage job postings, including creating, editing, and deleting job postings.

   - [Task 6.3: Implement job application management functionality](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/60)
     - Points: 2
     - Developing the backend logic and database queries to manage job applications, including viewing, approving, and rejecting applications.

## Additional Features

1. [As a candidate, I want to receive notifications whenever a new job is posted based on my selected filters so that I can apply on time.](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/114)
   - Description:  This user story focuses on enabling candidates to set specific filters for job postings based on their preferences, such as location, industry, or job title. Candidates will receive updates or notifications whenever a new job posting matches their selected filters. This feature ensures that candidates stay informed about relevant job opportunities, allowing them to apply promptly and increase their chances of securing a position.
   - Points: 10
   - Risks: Potential risks include challenges in implementing an efficient update and notification system, ensuring reliable filtering mechanisms, and handling data synchronization for updates.
   - Priority: Medium

   - [Task 7.1: Enhance UI components for setting job posting filters to be able to set alerts on selected job filters](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/115)
     - Points: 2
     -  Improve and enhance the user interface components that allow candidates to set their desired filtering criteria for job postings, including location, industry, or job title. Ensure a smooth and intuitive filtering experience for candidates.

   - [Task 7.2: Implement backend logic to keep track of candidate alerts on job post filters](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/116)
     - Points: 3
     - Develop and optimize the necessary backend logic to handle candidate preferences.

   - [Task 7.3: Implement backend logic to find new job posts that matches candidate alerts](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/117)
     - Points: 3
     - Develop and optimize the necessary backend logic to process all the selected filters, and identify job postings that match the specified criteria.

   - [Task 7.4: Enhance the job posting update and notification system](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/118)
     - Points: 2
     - Design and implement a notification system that sends updates to candidates when new job postings align with their selected filters. 

2. [As an employer, I want to send invitations to potential candidates so that I can schedule their interviews.](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/105)
   - Description: This user story involves providing employers with the functionality to send invitations to potential candidates for scheduling interviews. The feature streamlines the interview process and facilitates direct communication between employers and candidates.
   - Points: 8
   - Risks: Risks may include potential challenges in implementing a seamless communication system for sending invitations or potential privacy concerns related to handling candidate contact information.
   - Priority: Medium

   - [Task 8.1: Design UI components for sending interview invitations](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/106)
     - Points: 2
     - Design the user interface components that allow employers to send interview invitations to potential candidates

   - [Task 8.2: Implement backend logic for sending interview invitations](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/107)
     - Points: 4
     - Develop the backend logic to process interview invitations and facilitate communication between employers and candidates.

   - [Task 8.3: Handle notification and status update](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/108)
     - Points: 2
     - Integrate and update the notification and status of applications


3. [As a candidate, I want to filter job postings based on various criteria like location, industry, or job title so that I can better find the jobs matching my needs.](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/64)
   - Description: This user story focuses on providing candidates with the ability to filter job postings based on specific criteria, such as location, industry, or job title. Filtering options enhance the job search experience and help candidates find relevant job opportunities more efficiently.
   - Points: 11
   - Risks: Risks may include challenges in implementing efficient filtering mechanisms or potential performance issues when handling large datasets. There is also a risk of potential complexity in integrating multiple filtering criteria seamlessly.
   - Priority: High

   - [Task 9.1: Design UI components for job posting filtering](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/65)
     - Points: 2
     - Design the user interface components that allow candidates to specify their desired filtering criteria, such as location, industry, or job title.

   - [Task 9.2: Implement backend logic for filtering job postings](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/66)
     - Points: 3
     -  Develop the backend logic to process the filtering criteria and retrieve job postings that match the specified criteria.

   - [Task 9.3: Implement backend logic to save/bookmark job postings](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/89)
     - Points: 3
     -  Develop the backend logic to save/bookmark job postings

   - [Task 9.4: Design UI components to save/bookmark job postings](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/90)
     - Points: 3
     - Design the user interface components that allow candidates to bookmark filtered job postings

4. [As a employer, I want to browse the candidates with appropriate skills based on their portfolios (they need not necessarily have applied for the job post) so that I can proactively identify potential candidates.](https://github.com/sadmansh/GoldenBullets-Soen6011summer2023/issues/67)
   - Description: This user story focuses on providing employers with the ability to browse candidates' profiles and portfolios based on their skills and qualifications. Employers can search for potential candidates who may not have applied for a specific job posting but possess the desired skills and experiences.
   - Points: 14 
   - Risks: Risks may include challenges in implementing an efficient search and filtering mechanism for candidate profiles based on skills. There is also a risk of potential complexities in integrating with the database and ensuring data accuracy.
   - Priority: Medium

   - [Task 11.1: Design UI components for browsing candidate profiles]()
     - Points: 2
     - Design the user interface components that allow employers to search and browse candidate profiles based on skills and qualifications.

   - [Task 11.2:  Implement backend logic for searching and filtering candidate profiles]()
     - Points: 3
     - Develop the backend logic to process the search and filtering criteria and retrieve candidate profiles that match the specified skills and qualifications.

   - [Task 11.3:  Integrate with candidate portfolio data]()
     - Points: 3
     - Integrate the system with candidate portfolios, ensuring that the relevant skills and qualifications are extracted and searchable by employers.

   - [Task 11.4:  Shortlist/bookmark potential candidates]()
     - Points: 3
     - Add the backend logic to bookmark potential candidates

   - [Task 11.5:  Invite candidates to apply for job post]()
     - Points: 3
     - Add the backend logic to invite potential candidates to apply for the job post