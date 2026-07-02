# MEDITRACK
This project creates a Medicine Management Web App using Java, HTML, CSS, and JS to prevent missed doses and expired medicines. It features secure login, smart reminders, and a dashboard for tracking schedules, improving safety, reducing wastage, and enhancing overall healthcare management.
Vision and Mission
MediTracker's Vision is to empower chronic illness patients to take control of their health. Its Mission is to provide patients with a secure web application which allows them to keep logs of their medical records and report it back to their medical team.

Target Audience
The target audience for this application are both medical professionals who want to provide better patient care and chronic illness patients who want to take control of their health by improving their record keeping of their disease symptoms for their medical team and also for their own personal reference.

User Experience Design
Goals
Application Owner Goals
As the application owner, I want to improve the standard of care between patients and medical professionals
As the application owner, I want to provide medical professionals with a patient portal application to share with their patients so they can better monitor their health
As the application owner, I want to provide chronic illness patients with a way to create, read, update and delete medical data
As the application owner, I want to empower chronic illness patients to take control of their health
As the application owner, I want to provide a secure application to patients and medical professionals
Medical Professional Goals
As a medical professional, I want to improve the standard of patient care
As a medical professional, I want to provide my patients with a secure patient portal
As a medical professional, I want to empower my patients to take control of their medical condition(s) by keeping their own logs
As a medical professional, I want to better understand my patient's disease activity
The end users of this website will be chronic illness patients and their user stories are outlined below:

User Stories
As a patient, I want the main purpose of the website to be immediately apparent upon entering so I understand what the site is used for
As a patient, I want a web application which is easy to navigate on both mobile, tablet and desktop devices
As a patient, I want a website which is visually appealing and looks professional so I feel confident in storing my medical data
As a patient, I want to be able to register to create my own personal account and feel that my information is secure
As a patient, I want to be able to update my health profile with my personal details
As a patient, I want to be able to record my medical symptoms and have the ability to edit and delete data I no longer wish to record
As a patient, I want to be able to request an appointment with my medical team
Design Inspiration
Before developing this application, I dedicated time to exploring patient portal application design online and websites for hospitals and GPs to gather design inspiration. I used applications such as Pinterest, Behance and Google. These provided me with a richer understanding of the typical user interfaces for medical applications and the type of colour schemes used.

Features
Existing Features
MediTracker is a fully responsive website which offers users a login to a private dashboard area. Below I have gone into greater detail on how the website's features meet each of the user stories identified at the beginning of the README document:

As a patient, I want the main purpose of the website to be immediately apparent upon entering so I understand what the site is used for

The website displays the MediTracker logo in the top left corner which remains fixed across all site pages
The homepage includes a clear title and website description over the hero image which is immediatebly visible to users upon entering the site
The homepage includes an 'About' section which provides the user with further information on the application
The homepage displays a large and relevant hero image
As a patient, I want a web application which is easy to navigate on mobile, tablet and desktop devices

The website is fully responsive and rescales to preserve user experience across all device sizes
The website provides users with full functionality across different device types
The navigation menu resizes into a hamburger icon on smaller devices
A 'back-to-top' button is provided for users on the dashboard page to reduce scrolling when multiple logs are created and subsequently increase page length
A site wide footer which includes links to other pages, copyright and social icons
As a patient, I want a website which is visually appealing and looks professional so I feel confident in storing my medical data

The website uses consistent colours and styles throughout providing a pleasant user experience
There is a strong use of whitespace which helps to position items on the page and provide an intuitive design for the user
The strong brand colours and focus on UX/UI indicate a website which is secure and experienced in its offering
As a patient, I want to be able to register to create my own personal account and feel that my information is secure

Registration functionality is provided to users to access their own private dashboard area
The form provides users with a GDPR statement on storing their data and they are required to consent to this
The form requires users to create a username and password with a minimum of 5 characters
Sign out functionality is offered so users can exit their dashboard if using a shared device
All registered users can use the sign in functionality
As a patient, I want to be able to update my health profile with my personal details

The profile section on the dashboard is fully customisable by the user so they can create, read, update and delete their profile data
The profile section allows users to add an image, gender, date of birth and height to their profile
Defensive programming is use on the user dashboard to ensure nothing can be deleted without a two step approval
As a patient, I want to be able to record my medical symptoms and have the ability to edit and delete data I no longer wish to record

The dashboard provides users with functionality to create new logs to record their medical symptoms
Edit and delete functionality are applied to all new logs created by the user
Users can view all of their newly created logs on the dashboard
As a patient, I want to be able to request an appointment with my medical team

'Request Appointment' buttons are provided to the user on both the homepage and dashboard
Features To Be Implemented
Given the scope and timeframe for this project, not all features could be implemented. Other features to be added in the future include:

Filter logs by the date and status and display logs in order of date added
A 'Forgot Password' functionality
Add pagination to reduce scrolling and set the max number of logs displayed to 5 on the dashboard
Implement emailjs for the Request Booking functionality
Have the functionality to upload an image as opposed to using an image URL
Provide users with a walk through tutorial on how to use the Dashboard and update their profile and add logs
Provide the user with the last date they logged in on their Dashboard
Implement a medical professional login in a future release so they can access their patient data online
Back to top

Technologies Used
Languages
HTML was the main language used to create this website
CSS was used to add bespoke design
JavaScript was used to create interactive elements on the website
Python was used for the backend of the website
Libraries and Frameworks
