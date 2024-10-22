* Md. Imran Noor Emon 2131988642
* Mostakim Hossain 2131545042
* Muhammad Ahnaf Islam 2112347642
* Md.Musfiq Hossain 2132562642

# **Introduction**

## **Purpose**
The purpose of the ”Khuje Nao” app is to provide an efficient platform for users to report
and find lost items through a streamlined, user-friendly mobile application. It allows users
to report items they have lost or found, search for lost items based on various criteria,
and communicate with others about the retrieval of these items. This app aims to reduce
the stress and time associated with finding lost items by leveraging community reporting,
notifications, and GPS location tracking.

## **Intended Audience**
* App developers and testers: Responsible for creating, testing, and maintaining the application.
* End users: General public who need to report or find lost items.
* Admins: Individuals who will manage the platform, review reports, and handle
inappropriate content.

## **Intended Use**
The SRS is intended for development teams to implement the features of the app. It will
be used by developers to understand functional and non-functional requirements. It will
also be used by QA testers to ensure that all features work as intended.

## **Product Scope**
The ”Khuje Nao” app will allow users to report and search for lost items, view an activity
feed of recently lost and found items, bookmark items, and communicate directly through
phone numbers. It will include an admin system for overseeing content and blocking users
when necessary.

## **Risk Definitions**
Key risks include data privacy concerns, accuracy of GPS tracking, and ensuring proper
admin oversight to prevent misuse of the platform.

# **Overall Description**

## **User Classes and Characteristics**
* Regular Users: People who lose or find items and need the app to report or search for them.
* Admins: Individuals responsible for managing the platform, approving or rejecting reports, and maintaining order.
* Developers: Responsible for building and maintaining the app.

## **User Needs**
Users need a simple and intuitive interface to report or search for lost items. They need
assurance that their personal data, including mobile numbers and location data, will be
secure. Admins need a clear and efficient method to manage user reports.

## **Operating Environment**
The app will run on Android and iOS platforms. The back-end will be managed on a
server or cloud infrastructure capable of handling real-time data processing and storage.

## **Constraints**
* The app will require internet connectivity to upload reports, view the feed, and interact with others.
* Privacy regulations must be adhered to for storing and sharing user information.

## **Assumptions**
* Users will have GPS-enabled devices to provide location information.
* Admins will have the necessary tools and authority to manage reports effectively.

# **Requirements**

## **Functional Requirements**
* _Login/Signup System_
* * Users must be able to sign up, log in, and log out. Optionally, an OTP (One-Time Password) system may be implemented for added security during signup
or login.
* * * Sub-story 1.1:
As a new user, I want to register with my email or phone number, so that I can create an account and use the app.
<br/>Confirmation: A success message when a user registers, with an option for OTP. Failure messages for incorrect details.
* * * Sub-story 1.2: As a registered user, I want to log in using my credentials, So that I can access my account and report items.
<br/>Confirmation: A valid login leads to the home page. ”Remember me” functionality stores session details. Invalid login shows specific errors.

* _Lost Item Reporting_
* * Users can report lost items by uploading images, adding a description, and providing the GPS location (displayed on a small map).
* * * Sub-story 2.1: As a user, I want to report a lost item with an image and description, So that others can identify and help me find it.
<br/>Confirmation: Users can upload images and input detailed descriptions in a form. A success message confirms submission.
* * * Sub-story 2.2: As a user, I want to tag my lost item’s GPS location on a map, so that others know where it was last seen.
<br/>Confirmation: The system shows a small map where users can drop a location pin.

* _Found Item Reporting_
* *  Users who find items can report them, and the system will notify the user who reported the lost item when it is found.
* * * Sub-story 3.1: As a user, I want to submit a report when I find an item, so that the owner can be notified and claim it.
<br/>Confirmation: A report form allows users to describe the found item with an image and location.
* * * Sub-story 3.2: As a user, I want to notify the person who reported the lost item when I find it, so that they can recover their belongings quickly.
<br/>Confirmation: Notifications are sent to the original reporter when a found report matches their lost item.

* _Search Lost Item_
* * Users can search for lost items based on location, name, or type. Items can be bookmarked for future reference.
* * * Sub-story 4.1: As a user, I want to search for lost items using filters like location, type, or name so that I can quickly find reports that match my search.
<br/>Confirmation: Users can perform searches, and the results are displayed with relevant filters.
* * * Sub-story 4.2: As a user, I want to bookmark items of interest, So that I can track updates and revisit those items easily.
<br/>Confirmation: A bookmarked item appears in a user’s saved list.

* _Notifications_
* * Users will receive notifications twice daily at 12 PM and 6 PM. Example notification: “2 items were lost today at NSU, check if you find them.”
* * * Sub-story 5.1: As a user, I want to receive daily notifications about new lost
and found items, so that I stay updated and can help recover lost items.
<br/>Confirmation: Notifications are automatically pushed twice a day, with a message like ”2 items were lost today at NSU.”

* _Admin Management_
* * Admins can review lost and found item reports, mark false information, and block users if necessary.
* * * Sub-story 6.1: As an admin, I want to review lost item reports and verify their authenticity, so that I can maintain a trustworthy platform.
<br/>Confirmation: Admins can flag or remove reports marked as false and block users for repeated false information.
* * * Sub-story 6.2: As an admin, I want to block users who abuse the platform, so that I can ensure only legitimate reports are made.
<br/>Confirmation: Blocked users are restricted from posting further reports.

* _Activity Feed_
* * Users will see a real-time feed of recently reported lost and found items. Users can bookmark items from this feed.
* * * Sub-story 7.1: As a user, I want to view a feed of recent lost and found item reports, so that I can stay informed of the latest activity.
<br/>Confirmation: The feed updates in real-time, showing the latest submissions and status updates.
* * * Sub-story 7.2: As a user, I want to bookmark items directly from the activity feed, so that I can quickly save any item that interests me.
<br/>Confirmation: Users can bookmark items by tapping a button in the feed, saving it to their account.

* _Social Sharing_
* * Users can share lost or found item reports on social media platforms for increased visibility.
* * * Sub-story 8.1: As a user, I want to share my lost or found report on social media, So that more people can help find or return the item.
<br/>Confirmation: A shareable link is generated that users can post on platforms like Facebook or WhatsApp.

* _In-App Communication_
* * Users can communicate directly via phone numbers about lost or found items.
* * * Sub-story 9.1: As a user who found an item, I want to contact the person who lost it through their mobile number, So that I can arrange the return of the item directly.
<br/>Confirmation: Users can chat with each other within the app.

* _Language Support_
* * The app will support both English and Bangla languages.
* * * Sub-story 10.1: As a user, I want to switch between English and Bangla languages in the app, so that I can comfortably use it in my preferred language.
<br/>Confirmation: The app provides a toggle for switching languages, and the interface adjusts accordingly.

* _Server Management_
* * All data will be processed and managed through a server, ensuring real-time updates and notifications.
* * * Sub-story 11.1: As an admin, I want a server to handle all data processing, so that the app can scale and manage real-time activity efficiently.
<br/>Confirmation: All user data, reports, and notifications are processed and managed by the server in real-time.

## **Non-Functional Requirements**
### Performance 
The app must be responsive with minimal latency, especially for GPS-related tasks and notifications.
### Security
User data, particularly mobile numbers and GPS location, must be securely encrypted.
### Usability
The app should be intuitive, with a clean and simple user interface supporting both English and Bangla languages.
### Scalability
The system should be able to handle a large number of users and reports as the app gains popularity.
### Privacy
User data will be protected in compliance with data protection laws, including consent before sharing information publicly.

## **Link**
https://drive.google.com/file/d/1_-qmJ1TMORQS80ReItzF53rspHe-b0Ig/view?usp=drive_link