# Item 1: Wiki Documentation on GitHub

**ITEM1.A Team** 
* **Misa Amador Gonzalez**

Misa significantly enhanced our mobile application by developing an integrated event management system and a comprehensive calendar feature. He crafted the Event class to encapsulate event details such as title, time, and description, facilitating the management of event data across the app. His development of the NewEvent activity allowed users to create, save, and share detailed events, including optional file attachments, with these events being stored in Firebase Firestore within user-specific collections. He implemented functionalities for proper date and time formatting and file upload capabilities to Firestore. Additionally, Misa developed a “calendar” interface where users can view and manage their events and fetch event details based on selected dates. He also enabled event sharing via email within the app, allowing users to send invites by duplicating event details into a recipient’s event collection based on their email address.
* **Ivan Williams**

Ivan was responsible for developing the functionalities of our mobile applications, MainMenu and MyEvents. In the MainMenu activity, he established a central navigation hub from which users can access various parts of the application, including creating new events, viewing users' events, and accessing the calendar and account info. He implemented navigation through buttons that direct users to different activities. 

* **Hasibullah Ayoubi**

Hasibullah was responsible for developing functionalities for our mobile application, focusing on user authentication and account management. He implemented the user registration process, enabling new users to create accounts securely using Firebase authentication. Additionally, he developed the login functionality, allowing users to access their accounts by validating their credentials. Furthermore, Hasibullah enhanced the application's security features by integrating a password reset functionality, which assists users in recovering access to their accounts if they forget their passwords. 

**ITEM1.B:** [Updated Design Document](https://github.com/hasibayoubi/Project2/files/15140410/Updated.Design.Document.docx)

**Key Highlights:** 

The initial design document outlined several components for the homepage, including:

* Navigation
* Search function
* Template creation
* Events template
* Access to a calendar
* Event logging
* Event logs

However, the current implementation has omitted the Navigation and Search components. Additionally, we've renamed and revised the main components as follows:

* "Make a new template" is now "New Event"
* "Events template" has been changed to "My Events"
* We've retained "Access Calendar" and added "Account Info"

The original design also featured capabilities for sharing events and location tracking. These functionalities are not included in the current version. Furthermore, the ability to share events with others, as depicted in the original mockups, has not been implemented.

**ITEM 1.C:** Completion Discussion 

In the development of the Handy App, we successfully implemented a range of features designed to enhance event management and productivity for our users. Such as creating account, logging into account, reset forgotten password, adding a new event, showing events inside the calendar, account info and edit account info. Showing a list of my events in a separate interface is also complete and is added to the Handy homepage. Due to constraints encountered during the project, we have streamlined our focus and excluded the creation of adaptable templates for various event types, along with the functionalities of metadata usage, location tracking, and event sharing. These features were initially aimed at providing a more personalized and efficient scheduling experience. Our team has adjusted the project scope to prioritize the core functionalities that support effective event logging and scheduling, which remain central to the Handy App's value proposition.

<img width="1434" alt="Screenshot 2024-04-27 at 6 08 46 PM" src="https://github.com/hasibayoubi/Project2/assets/82474817/8f6152db-ff0f-4c63-bd74-699597a6ebdd">


**ITEM 1.D:** CODE Design, UML Class Hierarchy Diagram: 
<img src="https://github.com/hasibayoubi/Project2/assets/82474817/35baf4f6-6177-4f80-8a9d-0bf7f69536a8" width="1434" height="900">

 
**ITEM 1.E:** JUnit Test Cases: 

<img width="1440" alt="Event Test" src="https://github.com/hasibayoubi/Project2/assets/82474817/b3d7dcea-a6c5-4dc0-9b8d-e8ec80bb99b1">

<img width="1440" alt="Account Test" src="https://github.com/hasibayoubi/Project2/assets/82474817/b9edaebc-51e3-4480-81b9-ecf94db205e3">


**ITEM 1.F:** Issues Tracking Screen Shots + Presence on GitHub: using GitHub Project for your responsitory with Issues+Milestones(dates) create a Scrum/Kanban board and show screenshots of this board as it changes over time ---show towards the beginning of the project, the middle and the end.

<img width="1434" alt="GitHub 3" src="https://github.com/hasibayoubi/Project2/assets/82474817/92a9f668-0583-4804-9d1f-78185ea67482">

<img width="1440" alt="Github 2" src="https://github.com/hasibayoubi/Project2/assets/82474817/47f58626-f181-46e9-b19a-fefda5b38543">

<img width="1440" alt="Github1" src="https://github.com/hasibayoubi/Project2/assets/82474817/7fa4d523-3d18-44ae-a8ac-c2a27647a42b">



**ITEM 1.G:** System Level Testing:

* ITEM 1.G.1 App Testing: Work Instance 1-X: Show screenshots of using the application COMPLETELY.


<img src="https://github.com/hasibayoubi/Project2/assets/82474817/3434ff6b-adb1-4246-aa00-ff368367cd25" width="400" height="790">

<img src="https://github.com/hasibayoubi/Project2/assets/82474817/dc419c95-743b-4b3e-97a7-42d3475ac4f2" width="400" height="790">

<img src="https://github.com/hasibayoubi/Project2/assets/82474817/268b2ce7-522f-46d1-9e16-b8b451539fe4" width="400" height="790">

<img src="https://github.com/hasibayoubi/Project2/assets/82474817/7c7decce-75aa-4783-840b-f20bd031a29b" width="400" height="790">

<img src="https://github.com/hasibayoubi/Project2/assets/82474817/ba9cca9b-6055-4ffc-b787-d2b78ed30ecb" width="400" height="790">

<img src="https://github.com/hasibayoubi/Project2/assets/82474817/5e410818-c0fa-474a-aa08-60f01d38d0ec" width="400" height="790">

<img src="https://github.com/hasibayoubi/Project2/assets/82474817/f373ef5c-38f3-4268-bd12-2de5ff95e793" width="400" height="790">

<img src="https://github.com/hasibayoubi/Project2/assets/82474817/4d440d75-3674-4ff0-90d1-6adf8fa7cb11" width="400" height="790">

<img src="https://github.com/hasibayoubi/Project2/assets/82474817/4aa8369f-6e6d-48c8-8c62-efe957be882d" width="400" height="790">


* ITEM 1.G.2 Database Testing: Shows the results of the database before and after changes from the Work Instance 1-X (from ITEM 1.F.1) that alter the database. It is required to do a database, as discussed in class (Firestore).

<img width="1222" alt="5 useres database" src="https://github.com/hasibayoubi/Project2/assets/82474817/f570acf9-8b2e-400d-98b7-5a5b3644b0d8">

<img src="https://github.com/hasibayoubi/Project2/assets/82474817/14d7344b-e11d-4ba1-aa2a-7399027e8d1a" width="400" height="790">

<img width="1220" alt="6 users database" src="https://github.com/hasibayoubi/Project2/assets/82474817/3db8058c-5c40-4dda-a0f4-acdeaf138c9f">

<img width="1440" alt="firebase authentication" src="https://github.com/hasibayoubi/Project2/assets/82474817/9ba86d6e-c73f-4129-b6b0-2b56f0e4208f">


# ITEM 2: Code Documentation & Commenting of Code
[JavaDocs](https://hasibayoubi.github.io/Project2/com/example/handymobileapp/package-summary.html)

# ITEM 3: JUnit Testing Code: 

The JUnit testing code is provided in the GitHub Repository.

# ITEM 4: Code Styling 

Google Style Code has been written for this project.

# ITEM 5: Collaboration 
[Scrum Meeting and Code Review](https://www.youtube.com/watch?v=BulyhKTnb8w&list=PLs4tAWqBB3NlzW_kJXsw6bOqZAeB3DC0v&index=1&t=127s)

# ITEM 6: Functionality 

The application is fully functional. MY EVENTS section, which was not working at the time of submission, is now working and shows a list of all added events.

# ITEM 7: Presentation
* ITEM 7.A Class Presentation: This presentation will be done in class. 
* ITEM 7.B [YouTube Presentation](https://youtu.be/9CUytleMuWo)

# ITEM 8: Peer Evaluation: 

The evaluation will be completed on Canvas.
