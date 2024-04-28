# Item 1: Wiki Documentation on GitHub

**ITEM1.A Team** 
* **Misa Amador Gonzalez**

Misa significantly enhanced our mobile application by developing an integrated event management system and a comprehensive calendar feature. He crafted the Event class to encapsulate event details such as title, time, and description, facilitating the management of event data across the app. His development of the NewEvent activity allowed users to create, save, and share detailed events, including optional file attachments, with these events being stored in Firebase Firestore within user-specific collections. He implemented functionalities for proper date and time formatting and file upload capabilities to Firestore. Additionally, Misa developed a “calendar” interface where users can view and manage their events and fetch event details based on selected dates. He also enabled event sharing via email within the app, allowing users to send invites by duplicating event details into a recipient’s event collection based on their email address.
* **Ivan Williams**

Ivan was responsible for developing the functionalities of our mobile applications, MainMenu and MyEvents. In the MainMenu activity, he established a central navigation hub from which users can access various parts of the application, including creating new events, viewing users' events, and accessing the calendar and account info. He implemented navigation through buttons that direct users to different activities. 

* **Hasibullah Ayoubi**

Hasibullah was responsible for developing functionalities for our mobile application, focusing on user authentication and account management. He implemented the user registration process, enabling new users to create accounts securely using Firebase authentication. Additionally, he developed the login functionality, allowing users to access their accounts by validating their credentials. Furthermore, Hasibullah enhanced the application's security features by integrating a password reset functionality, which assists users in recovering access to their accounts if they forget their passwords. 

**ITEM1.B:** Updated Design Document 
[Updated Design Document.docx](https://github.com/hasibayoubi/Project2/files/15140410/Updated.Design.Document.docx)


**ITEM 1.C:** Completion Discussion 


In the development of the Handy App, we successfully implemented a range of features designed to enhance event management and productivity for our users. Such as creating account, logging into account, reset forgotten password, adding a new event, showing events inside the calendar, account info and edit account info. Showing a list of my events in a separate interface is almost complete and is added to the Handy hompage but does not show the list of added events. Due to constraints encountered during the project, we have streamlined our focus and excluded the creation of adaptable templates for various event types, along with the functionalities of metadata usage, location tracking, and event sharing. These features were initially aimed at providing a more personalized and efficient scheduling experience. Our team has adjusted the project scope to prioritize the core functionalities that support effective event logging and scheduling, which remain central to the Handy App's value proposition.

<img width="1434" alt="Screenshot 2024-04-27 at 6 08 46 PM" src="https://github.com/hasibayoubi/Project2/assets/82474817/8f6152db-ff0f-4c63-bd74-699597a6ebdd">


**ITEM 1.D:** CODE Design, UML Class Hierarchy Diagram: 

![IMG_5081](https://github.com/hasibayoubi/Project2/assets/82474817/35baf4f6-6177-4f80-8a9d-0bf7f69536a8)

 
ITEM 1.E: JUnit Test Cases (20 points): show the results of running each JUnit Test Case and if errors discuss them. You should have JUnit test cases for each class in Java with the exception of any GUI/Interface class.

ITEM 1.F: Issues Tracking Screen Shots + Presence on GitHub (20 points): using GitHub Project for your responsitory with Issues+Milestones(dates) create a Scrum/Kanban board and show screenshots of this board as it changes over time ---show towards the beginning of the project, the middle and the end.

ITEM 1.G: System Level Testing:

* ITEM 1.G.1 App Testing (15 points): Work Instance 1-X: Show screenshots of using the application COMPLETELY.
* ITEM 1.G.2 Database Testing (30 points) Shows the results of the database before and after changes from the Work Instance 1-X (from ITEM 1.F.1) that alter the database. It is required to do database as discussed in class (Firestore).

<img width="1222" alt="5 useres database" src="https://github.com/hasibayoubi/Project2/assets/82474817/f570acf9-8b2e-400d-98b7-5a5b3644b0d8">


![Grow](https://github.com/hasibayoubi/Project2/assets/82474817/14d7344b-e11d-4ba1-aa2a-7399027e8d1a)



<img width="1220" alt="6 users database" src="https://github.com/hasibayoubi/Project2/assets/82474817/3db8058c-5c40-4dda-a0f4-acdeaf138c9f">

<img width="1440" alt="firebase authentication" src="https://github.com/hasibayoubi/Project2/assets/82474817/9ba86d6e-c73f-4129-b6b0-2b56f0e4208f">



# ITEM 2: Code Documentation & commenting of code
* JavaDoc comments: before each class, before each class variable, before each method
"In-code" comments: within each method to describe what is going on inside the methods

# ITEM 3: JUnit Testing Code
* Unit testing code for EVERY class in your project except for GUI classes. Testing should be as rigorous as the class allows. Points evaluations per class = 40 points/#classes in your project. See ITEM1.C for how to provide the required documentation.
NOTE: System level testing is demonstrated in ITEM 7.B

# ITEM 4: Code Styling 
* Follow Code Styling guidelines stipulated in class and in Google Styling guide for Java

# ITEM 5: Collaboration 
* Create a YouTube video showing a Scrum/Agile focused team meeting --where everyone does a standup and ALSO there is a code review session. Turn in URL here.

# ITEM 6: Functionality 
* Points for completion of design + the application is currently fully functioning. Partial credit for lack of completion or run-time issues.

# ITEM 7: Presentation
* ITEM 7.A Class Presentation (25 points) :Your group will be called to present your work live
* ITEM 7.B [YouTube Presentation](https://www.youtube.com/playlist?list=PLs4tAWqBB3NlzW_kJXsw6bOqZAeB3DC0v)
# ITEM 8: Peer Evaluation 
* Peer evaluation of other groups performed. You will be assigned 3 groups to review. You earn up to 15 points per review depending on how complete and accurate your review is this will be evaluated by INSTRUCTOR.
