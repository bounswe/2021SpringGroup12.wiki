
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

## 1 Functional Requirements

  <details>
    <summary> 1.1 User Requirements </summary>
    
* 1.1.1 Goals 
   * 1.1.1.1 Users shall be able to add goals.
   * 1.1.1.2 Users shall be able to add subgoals to the goals.
   * 1.1.1.3 Users should be able to modify (delete or edit) their goals and subgoals.
   * 1.1.1.4 Users should be able to edit description and resources of a goal and subgoal. 
   * 1.1.1.5 Users should be able to add a tag to a goal or a subgoal.
   * 1.1.1.6 Users should be able to add additional resources into the description of their goals.
   * 1.1.1.7 Users shall be able to view and assess their goals.

* 1.1.2 User Interface 
   * 1.1.2.1 Users should be able to track their progress over time.
   * 1.1.2.2 Users should be able to see the relations among the activities.
   * 1.1.2.3 Users shall be able to see their analytics.

* 1.1.3 Interaction
   * 1.1.3.1 Users shall be able to interact with other people using group goals.

* 1.1.4 Notifications
   * 1.1.4.1 Users shall be able to get notifcations of their goals.
   
  </details> 

  <details>
    <summary> 1.2 System Requirements </summary>

  * 1.2.1 Goals
    * 1.2.1.1 The system shall provide sub-goals or tasks for goals
    * 1.2.1.2 The system shall provide description segment for goals
    * 1.2.1.3 The system shall make other people be able to join goals
    * 1.2.1.4 The system shall take feedback from users about goals
 
  * 1.2.2 Searching
    * 1.2.2.1 System shall allow users to search for the other users
    * 1.2.2.2 System shall let the users search for a goal or similar goals with tags
    * 1.2.2.3 System shall support semantic search, which provides users to find semantically similar goals

  * 1.2.3 Notification
    * 1.2.3.1 System shall send notifications
  
  * 1.2.4 Analytics
    * 1.2.4.1 System shall provide analytics

  * 1.2.5 User Interaction
    * 1.2.5.1 System shall provide user interaction since the users shall be able to set group goals

  </details> 

## 2 Non-Functional Requirements

  <details>
    <summary> 2.1 Standarts </summary>

   * 2.1.1 The system shall use the W3C Activity Stream Standart 2.0 for subscriptions and notifications.
   * 2.1.2 The system shall support semantic tags and these semantic tags should be supported with wikidata.org

  </details> 
 
  <details>
    <summary> 2.2 Security </summary>

   * 2.2.1 User passwords shall be encrypted.
   * 2.2.2 Personal information should be respected. 
   * 2.2.3 The system should use confirmation mail. 
   * 2.2.4 The System shall use HTTPS.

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
   



  `Additional requirements will be added after customer meeting.`
