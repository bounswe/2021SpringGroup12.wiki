# Glossary


 - **Credentials**: Users' identifiable information and details to log in. 

 - **Encryption**: The method by which information is converted into secret code that hides the information's true meaning.

 - **Entity**: Comprehensive term for Tasks, Routines, Questions and Reflections.

 - **Goal**: Task or tasks that users can set and track their progress on the application.
      - **Subgoal**: A task that is a smaller part of a goal.
      - **Description**: A brief explanation of a particular goal.

 - **Guest**: A user that hasn’t registered yet.
 
 - **Item**: Comprehensive term for Goals, Subgoals and Entities.

 - **Resources**: Useful materials beneficial to achieve a specific goal.

 - **Reflections**: General evaluation about experiences during a goal.

 - **Questions**: A user's illustrative self-questions regarding to a specific goal. They help users to clarify the path of their goals.  

 - **Search**: A tool that helps a user to find similar goals according to their input keywords. 
      - **Semantic Search**: A search method that uses context to use the meaning of the search instead of the literal words.

 - **Semantic tag**: Tag that defines the theme of a goal clearly, used in semantic search. 

 - **User**: A person who uses the application to reach their goals.
      - **Group**: Multiple users who are working on a common goal.

 - **User Interface**: The point of human-computer interaction and communication on a device or app.

 - **Visibility**: A property which specifies a goal is whether private or public.



## 1 Functional Requirements

  <details>
    <summary> 1.1 User Requirements </summary>

* 1.1.1 Guests	
  * 1.1.1.1 Guests shall accept the Terms of Use and Privacy Policy in order to register.
  * 1.1.1.2 Guests shall enter their e-mail, name, surname, and choose a password in order to sign up. Confirmation mail should be used in this process.
  * 1.1.1.3 Guests should be able to sign up using their Google accounts.
  * 1.1.1.4 Guests shall be able to search for both public goals and users using marketplace.

* 1.1.2 Login
  * 1.1.2.1 Users shall be able to login by using their credentials. Credentials consists of e-mail address and password.
  * 1.1.2.2 Users should be able to login using their Google accounts.
  * 1.1.2.3 Users shall be able to reset their passwords in case of forgetting. Confirmation mail should be used in this process.

* 1.1.3 Users
  * 1.1.3.1 Users shall be able to add their goals which contains a title, a description and subgoal(s).
  * 1.1.3.2 Users shall be able to rate their efforts towards their tasks and routines after deadline.
  * 1.1.3.3 Users shall be able to describe the practices that support these goals under resources section.
  * 1.1.3.4 Users shall be able to view and assess their progress using analytics section.
    * 1.1.3.4.1 Users should be able to filter these analytics with respect to time. 
  * 1.1.3.5 Users shall be able to add the related resources to their goals.
  * 1.1.3.6 Users shall be able to modify their entities, goals, subgoals. 
    * 1.1.3.6.1 Users shall be able to modify titles.  
    * 1.1.3.6.2 Users shall be able to modify descriptions.
  * 1.1.3.7 Users shall be able to connect entities, goals, subgoals to others.  
  * 1.1.3.8 Users shall be able to tag goals with semantic tags.
  * 1.1.3.9 Users shall be able to search goals in marketplace. They may use tags while searching as well.
  * 1.1.3.10 Users shall be able to add goals that came out of the search to themselves.
  * 1.1.3.11 Users shall be able to delete goals.
  * 1.1.3.12 Users shall be able to tag items with semantic tags.
  * 1.1.3.13 Users should be able to mute and enable notifications.
  * 1.1.3.14 Users shall be able to see the items of the other users they are following in their feed.
  * 1.1.3.15 Users shall be able to add entities. 
    * 1.1.3.15.1 They shall be able to add standalone entities.
    * 1.1.3.15.2 They shall be able to add entities under other items.
  * 1.1.3.16 Users shall be able to edit and search entities. 

* 1.1.4 Groups
  * 1.1.4.1 All group members shall be registered users. 
  * 1.1.4.2 Users shall be able to invite others using the invitation code (token). This action makes the goal a group goal.
  * 1.1.4.3 Users shall be join others' goals using invitation code (token).
  * 1.1.4.2 Members of the groups shall be able to rate their efforts towards entities after completing (or maybe failing to complete) them.
  * 1.1.4.3 Members of the groups shall be able to describe the practices that support this group goal under resources section.
  * 1.1.4.4 Members of the groups shall be able to view and assess their progress using analytics section.
  * 1.1.4.5 Members of the groups shall be able to add the related resources to group goal.
  * 1.1.4.7 Members of the groups shall be able to modify the entities or subgoals.
  * 1.1.4.8 Members of the groups shall be able to tag items with semantic tags.

* 1.1.5 Interaction Between Users
  * 1.1.5.1 Users shall be able to visit others' personal page if their visibiliy is set to public, and see their public goals and analytics.
  * 1.1.5.2 Users shall be able to follow other users.
  * 1.1.5.3 Users should be able to take notifications about the users they follow. 
    * 1.1.5.3.2 These notifications should be about their new goals, feedbacks, entities.
    * 1.1.5.3.2 Users should be able to mute or enable these notifications.


* 1.1.6 User Interface
  * 1.1.6.1 Users shall be able to track their progress over time.
  * 1.1.6.2 Users shall be able to see their analytics related to their goals and effort expended on these goals.

  </details> 

  <details>
    <summary> 1.2 System Requirements </summary>

  * 1.2.1 Goals / Subgoals
    * 1.2.1.1 The system shall take feedback from users about goals / subgoals.
    * 1.2.1.2 The system shall provide resources section under goals / subgoals. This section should takes text, photo or question-answer as input. 

  * 1.2.2 Searching
    * 1.2.2.1 The system shall support semantic search, which provides users to find semantically similar goals.
    * 1.2.2.2 The system shall show the users and guests popular and trending goals.

  * 1.2.3 Notifications
    * 1.2.3.1 The system shall send notifications.
    * 1.2.3.2 The system shall notify users regarding development with respect to a plan or others' in case of collaborative contexts. 
    * 1.2.3.3 The system shall notify users 1 hour before the start time of their tasks and routines.

  * 1.2.4 Analytics
    * 1.2.4.1 The system shall provide analytics about activities those have common lifetimes.
    * 1.2.4.2 The system shall provide analytics about related activities.

  * 1.2.5 Profile Management
    * 1.2.5.1 The system shall provide visibility options to users for their profiles.
    * 1.2.5.3 The system shall let users to view others' and their goals.

  * 1.2.6 Questions / Reflections
    * 1.2.6.1 The system shall let users to set reminders for questions.
    * 1.2.6.2 The system shall let users to mark questions as resolved.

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
   * 2.2.2 The system should use confirmation mail upon signing up and password resetting. 
   * 2.2.3 The System shall use HTTPS protocol.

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

