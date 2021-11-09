# Details

* Location: Cmpe 451 Lab Session, Zoom
* Date: 09.11.2021
* Time: 15:00 - 17:00
  
### Attendees 

- [x] Veyis
- [x] Berk
- [x] Refika
- [x] Berat 
- [x] Batuhan
- [x] Burakcan
- [x] İhsan 
- [x] Ömer
- [x] Zeynep Hoca
- [x] Suzan Hoca

# Agenda

* Deciding who is going to do what in the upcoming presentation: scenario creators, presenters, notetakers. 
* Deciding data transfer protocol between backend and clients.


# Meeting Notes

* Android and Frontend teams will create a scenario for their applications. Scenarios will be cross platform. For example data sent in Android app should be visible from Web app.
* Notetaker in the demo is decided: Veyis.
* Subgroups will decide theie presenters internally until Friday.
* Burakcan will initialize Github Actions workflow.
* Veyis will send Dockerfiles and a docker-compose.yml file to Burakcan.
* Decided that server should return object id's of child entities as a response rather than objects. For example, a goal may have tens of subgoals. When client side requested a goal, only ids of the subgoals should be returned.
* Decided to store "resources" in the database. (resources may be image or text, check grossary of requirements for detail.)
* Decided that a goal will automatically marks as finished after the completion of all of its entities.
* Decided that there should be multiple DTO's of each entities for different cases.
* Decided that Android app will have collapsible view of goals. Fetching data only upon expanding a goal.
* Decided finishing coding until Sunday and merging code after that.
* Decided having another meeting on Saturday, 21:00.

# Actions
| Person | Action | Deadline |
|--------|--------|----------|
Frontend Team|Creating a scenario|12.11.2021<br />@23.59
Frontend Team|Choosing a presenter|12.11.2021<br />@23.59
Android Team|Creating a scenario|12.11.2021<br />@23.59
Android Team|Creating a scenario|12.11.2021<br />@23.59
Burakcan|Initializing Github Actions workflow|10.11.2021<br />@23.59
Burakcan and Veyis|Deploying to AWS|11.11.2021<br />@23.59
Each team|Finishing implementation of goalspace|14.11.2021<br />@23.59
