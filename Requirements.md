
## Glossary
 - **User**: A person who uses the application to reach their goals.
      - **Group**: Multiple users who are working on a common goal.
 
 - **Goal**: Task or tasks that users can set and track their progress on the application.
      - **Subgoal**: A task that is a smaller part of a goal.
      - **Description**: A brief explanation of a particular goal.
      - **Resource**: Materials that can help users complete their goal.
 
 - **Feedback**: A user’s evaluations on their progress on a particular goal.

 - **Search**: A tool that helps a user to find similar goals according to their input keywords. 
      - **Semantic Search**: A search method that uses context to use the meaning of the search instead of the literal words.

 - **Encryption**: The method by which information is converted into secret code that hides the information's true meaning.

 - **User Interface**: The point of human-computer interaction and communication on a device or app.

 - **Guest**: A user that hasn’t registered yet.

 - **Credentials**: Users' identifiable informations and details to log in. 

 - **Semantic tag**: Tag that defines the content of a goal clearly, used in semantic search. 


## 1 Functional Requirements

  <details>
    <summary> 1.1 User Requirements </summary>

* 1.1.1 Guests	
  * 1.1.1.1 Guests shall accept the Terms of Use and Privacy Policy in order to register.
  * 1.1.1.2 Guest shall enter their e-mail, name, surname, and choose a password in order to sign up. Confirmation mail should be used in this process.

* 1.1.2 Login
  * 1.1.2.1 Users shall be able to login by using their credentials. Credentials consists of e-mail address and password.
  * 1.1.2.2 Users shall be able to reset their passwords in case of forgetting. Confirmation mail should be used in this process.
   
* 1.1.3 Users
  * 1.1.3.1 Users shall be able to add their goals which contains a title, a description and sub goal(s).
  * 1.1.3.2 Users shall be able to describe their effort towards their goals.
  * 1.1.3.3 Users shall be able to describe the practices that support these goals.
  * 1.1.3.4 Users shall be able to view and assess their progress.
  * 1.1.3.5 Users shall be able to add the related resources to their goals.
  * 1.1.3.6 Users shall be able to track how well they are complying with their plans.
  * 1.1.3.7 Users shall be able to modify their goals.
  * 1.1.3.8 Users shall be able to see the relations among the activities.
  * 1.1.3.9 Users shall be able to tag goals, sub goals, tasks with semantic tags.
  * 1.1.3.10 Users shall be able to search goals using tags.
  * 1.1.3.11 Users shall be able to add goals that came out of the search to themselves. Also, they shall be able to modify before adding.
  * 1.1.3.12 Users shall be able to delete goals.
  * 1.1.3.13 Users shall be able to mute and enable notifications.

* 1.1.4 Groups
  * 1.1.4.1 Users shall be able to invite others using a code. This action makes the goal a group goal.
  * 1.1.4.2 Members of the groups shall be able to describe their effort towards their goals.
  * 1.1.4.3 Members of the groups shall be able to describe the practices that support these goals.
  * 1.1.4.4 Members of the groups shall be able to view and assess their progress.
  * 1.1.4.5 Members of the groups shall be able to declare the related resources to their goals.
  * 1.1.4.6 Members of the groups shall be able to track how well they are complying with their plans.
  * 1.1.4.7 Members of the groups shall be able to modify their goals.
  * 1.1.4.8 Members of the groups shall be able to see the relations among the activities.
  * 1.1.4.9 Members of the groups shall be able to tag items with semantic tags.

* 1.1.5 User Interface
  * 1.1.5.1 Users shall be able to track their progress over time.
  * 1.1.5.2 Users shall be able to see the relations among the activities.
  * 1.1.5.3 Users shall be able to see their analytics related to their goals and effort expended on these goals.

  </details> 

  <details>
    <summary> 1.2 System Requirements </summary>

  * 1.2.1 Goals
    * 1.2.1.1 The system shall provide sub-goals for goals and tasks for sub-goals.
    * 1.2.1.2 The system shall provide description segment for goals.
    * 1.2.1.3 The system shall make other people be able to join goals via invite link.
    * 1.2.1.4 The system shall take feedback from users about goals.
 
  * 1.2.2 Searching
    * 1.2.2.1 The system shall let the users search for a goal or similar goals with tags.
    * 1.2.2.2 The system shall support semantic search, which provides users to find semantically similar goals.

  * 1.2.3 Notification
    * 1.2.3.1 The system shall send notifications.
    * 1.2.3.2 The system shall notify users regarding development with respect to a plan or others' in case of collaborative contexts. 
    * 1.2.3.3 The system shall notify users 1 hour before the start time of their tasks.

  * 1.2.4 Analytics
    * 1.2.4.1 System shall provide analytics to users using their feedbacks.

  * 1.2.5 Groups
    * 1.2.5.1 The system shall let users to invite their friends using a code to a common goal.
    * 1.2.5.1 The system shall let users to invite their friends using a code.



  </details> 

## 2 Non-Functional Requirements

  <details>
    <summary> 2.1 Standarts </summary>

   * 2.1.1 The system shall use the W3C Activity Stream Standart 2.0 for subscriptions and notifications.
   * 2.1.2 The system shall support semantic tags and these semantic tags should be supported with wikidata.org

  </details> 
 
  <details>
    <summary> 2.2 Security </summary>

   * 2.2.1 User passwords shall be encrypted before storing in database using md5 or better hashing algorithms.
   * 2.2.2 Personal information should be respected. 
   * 2.2.3 The system should use confirmation mail upon signing up and password resetting. 
   * 2.2.4 The System shall use HTTPS protocol.

  </details> 

  <details>
    <summary> 2.3 Portability </summary>

   * 2.3.1 The system should support modern web browsers.
   * 2.3.2 Android application should support mid-tier mobile phones.

  </details>
  
  <details>
    <summary> 2.4 Privacy </summary>

   * 2.4.1 Users should accept Privacy Policy and Terms Of Use when they sign up.
   * 2.4.2 The System shall protect the user data under [KVKK](https://kvkk.gov.tr/) and [GDPR](https://gdpr-info.eu/) rules. 

  </details>  

