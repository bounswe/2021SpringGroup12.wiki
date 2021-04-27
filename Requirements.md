# Glossary
 - **User**: A person who uses the application to reach their goals.
      - **Group**: Multiple users who are working on a common goal.

 - **Goal**: Task or tasks that users can set and track their progress on the application.
      - **Subgoal**: A task that is a smaller part of a goal.
      - **Description**: A brief explanation of a particular goal.
      - **Resource**: Materials that can help users complete their goal.

 - **Content**: Goals and goal-relevant posts of a user.

 - **Resources**: Useful materials beneficial to achieve a specific goal.

 - **Questions**: A user's illustrative self-questions regarding to a specific goal. They help users to clarify the path of their goals.  

 - **Reflections**: General evaluation about experiences during a goal.

 - **Visibility**: A property which specifies a goal is whether private or public.

 - **Feedback**: A user’s evaluations on their progress on a particular goal.

 - **Search**: A tool that helps a user to find similar goals according to their input keywords. 
      - **Semantic Search**: A search method that uses context to use the meaning of the search instead of the literal words.

 - **Encryption**: The method by which information is converted into secret code that hides the information's true meaning.

 - **User Interface**: The point of human-computer interaction and communication on a device or app.

 - **Guest**: A user that hasn’t registered yet.

 - **Credentials**: Users' identifiable information and details to log in. 

 - **Semantic tag**: Tag that defines the content of a goal clearly, used in semantic search. 

 - **Entity**: Comprehensive term for Task, Routine, Question and Reflection.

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
  * 1.1.3.6 Users shall be able to track how well they are complying with their goals.
  * 1.1.3.7 Users shall be able to modify their goals. 
    * 1.1.3.7.1 Users shall be able to modify title of the goals.  
    * 1.1.3.7.2 Users shall be able to modify description of the goals.
    * 1.1.3.7.3 Users shall be able to modify visibility of the goals.
    * 1.1.3.7.4 Users shall be able to apply listed modifications to the sub-goals as well.
  * 1.1.3.8 Users shall be able to connect questions, relations, goals, subgoals, tasks, routines to others.  
  * 1.1.3.9 Users shall be able to tag goals with semantic tags.
  * 1.1.3.10 Users shall be able to search goals in marketplace. They may use tags while searching as well.
  * 1.1.3.11 Users shall be able to add goals that came out of the search to themselves.
  * 1.1.3.12 Users shall be able to delete goals.
  * 1.1.3.13 Users shall be able to tag items with semantic tags.
  * 1.1.3.14 Users should be able to mute and enable notifications.
  * 1.1.3.15 Users shall be able to see the contents of the other users they are following in their feed.
  * 1.1.3.16 Users shall be able to add questions.
  * 1.1.3.17 Users shall be able to add reflections. 
  

* 1.1.4 Groups
  * 1.1.4.0 All group members shall be registered users. 
  * 1.1.4.1 Users shall be able to invite others using a code. This action makes the goal a group goal.
  * 1.1.4.2 Members of the groups shall be able to rate their efforts towards subgoals or tasks after completing (or maybe failing to complete) them.
  * 1.1.4.3 Members of the groups shall be able to describe the practices that support this group goal under resources section.
  * 1.1.4.4 Members of the groups shall be able to view and assess their progress using analytics section.
  * 1.1.4.5 Members of the groups shall be able to add the related resources to group goal.
  * 1.1.4.6 Members of the groups shall be able to track how well they are complying with their tasks.
  * 1.1.4.7 Members of the groups shall be able to modify the subgoals or tasks.
  * 1.1.4.8 Members of the groups shall be able to tag items with semantic tags.

* 1.1.5 Interaction Between Users
  * 1.1.5.1 Users shall be able to visit others' personal page if their visibiliy is set to public, and see their public goals and analytics.
  * 1.1.5.2 Users shall be able to follow other users.
  * 1.1.5.3 Users should be able to take notifications about the users they follow. 
    * 1.1.5.3.2 These notifications should be about their new goals, feedbacks, tasks/routines.
    * 1.1.5.3.2 Users should be able to mute or enable these notifications.


* 1.1.6 User Interface
  * 1.1.6.1 Users shall be able to track their progress over time.
  * 1.1.6.2 Users shall be able to see their analytics related to their goals and effort expended on these goals.

  </details> 

  <details>
    <summary> 1.2 System Requirements </summary>

  * 1.2.1 Goals
    * 1.2.1.1 The system shall provide sub-goals for goals, and tasks and routines for sub-goals.
    * 1.2.1.2 The system shall provide description segment for goals.
    * 1.2.1.3 The system shall make other people be able to join goals via invite link.
    * 1.2.1.4 The system shall take feedback from users about goals.
    * 1.2.1.5 The system shall provide resources section under goals. This section should takes text, photo or question-answer as input. 
    * 1.2.1.6 The system shall provide visibility options for goals.

  * 1.2.2 Searching
    * 1.2.2.1 The system shall let the users and guests search for a goal or similar goals which have public visibility. Users shall use tags while searching as well.
    * 1.2.2.2 The system shall let the users and guests search for other users which have public visibility.
    * 1.2.2.3 The system shall support semantic search, which provides users to find semantically similar goals.
    * 1.2.2.4 The system should let the users to sort search results according to date from last to first or reverse and also according to popularity and alphabetically.
    * 1.2.2.5 The system shall show the users and guests popular and trending goals.

  * 1.2.3 Notifications
    * 1.2.3.1 The system shall send notifications.
    * 1.2.3.2 The system shall notify users regarding development with respect to a plan or others' in case of collaborative contexts. 
    * 1.2.3.3 The system shall notify users 1 hour before the start time of their tasks.
    * 1.2.3.4 The system shall notify users about the other users they follow. 
      * 1.2.3.4.1 These notifications should be about new goals, feedbacks, tasks/routines of other users they follow.
    * 1.2.3.5 The system shall let users to mute or enable notifications.

  * 1.2.4 Analytics
    * 1.2.4.1 The system shall provide analytics to users using their feedbacks to the taks-routines they performed (or failed to perform).
    * 1.2.4.2 The system should let users to filter these analytics with respect to time.
    * 1.2.4.3 The system shall provide analytics about activities those have common lifetimes.
    * 1.2.4.4 The system shall provide analytics about related activities.

  * 1.2.5 Groups
    * 1.2.5.1 The system shall let users to invite their friends using a code to a common goal.
    * 1.2.5.1 The system shall let users to join their friends using a code.

  * 1.2.6 Profile Management
    * 1.2.6.1 The system shall provide visibility options to users for their profiles.
    * 1.2.6.2 The system shall provide visibility options to users for each goal. 
    * 1.2.6.3 The system shall let users to search for public accounts and goals.
    * 1.2.6.4 The system shall let users to view others' goals.
    * 1.2.6.5 The system shall let users to visit others' personal page if their visibiliy is set to public, and see their public goals and analytics.
    * 1.2.6.6 The system shall let users to follow other users.

  * 1.2.7 Questions / Reflections
    * 1.2.7.1 The system shall let users to create questions / reflections.
      * 1.2.7.1.1 The system let users to create standalone questions / reflections.
      * 1.2.7.1.2 The system let users to create questions / reflections under goals, subgoals, tasks or routines.
    * 1.2.7.2 The system shall let users to add other questions / reflections under questions / reflections page.
    * 1.2.7.2 The system shall let users to edit questions / reflections.
    * 1.2.7.3 The system shall let users to search questions / reflections.
    * 1.2.7.4 The system shall let users to set reminders for questions.
    * 1.2.7.5 The system shall let users to mark questions as resolved.
    * 1.2.7.6 The system shall provide visibility options for questions / reflections.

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

