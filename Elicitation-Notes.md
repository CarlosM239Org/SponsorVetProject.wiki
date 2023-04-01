## General Techniques
Interviews: Having casual chats with stakeholders to learn about what they need, what they're looking for, and their likes and dislikes.

Scenarios: Making up relatable situations or stories that show how people would use the system, helping stakeholders picture how it works and spot any issues or ways to make it better.

Prototyping: Creating an early version of the system or parts of it to let stakeholders see how the final product might look and work, and to get their input on how to fine-tune it.

Surveys and questionnaires: Sending out written or online forms to quickly collect info from lots of stakeholders.

Workshops and focus groups: Getting a bunch of stakeholders together to talk and brainstorm about ideas, requirements, and possible solutions in a friendly, cooperative setting.

Document analysis: Looking through existing paperwork, like project reports, user guides, or research on competitors, to find useful info for the project.

## Examples of Stakeholders
Project sponsor: The person or group funding the project and responsible for its successful completion.
Project manager: The person responsible for planning, executing, and closing the project.
Development team: The group responsible for creating the software system.
Marketing team: The group responsible for promoting the software and attracting users.
End-users: The people who will use the software system to achieve their goals.

## Identifying stakeholders
Analyze the project's goals, objectives, and scope to determine who might be affected by the project.
Consult with the project sponsor and project manager to identify key stakeholders.
Review organizational charts, roles, and responsibilities to find potential stakeholders.
Identify external stakeholders, such as regulatory bodies, customers, or partners, who may have an interest in the project.

## Sources
Stakeholders: Individuals or groups who care about the project and can offer helpful insights about their wants and hopes.
Existing systems: Checking out how things work now to find weaknesses and spots that could be better.
Market research: Gathering information on competitors, trends, and customer preferences to inform the requirements.
Regulatory requirements: Knowing the laws and rules that might impact the system's needs.

link to User Characteristics page:
https://github.com/CarlosM239Org/SponsorVetProject/wiki/User-Characteristics

# Use Cases
Description Paragraph:

Use cases are important when designing and building systems because they help show how it should interact with its users. The main parts of a use case include the title, identifier, and summary, which show the use case's goals and functions. The people who interact with the system, known as actors, are also defined. Preconditions set up the starting conditions needed for the use case to happen. While postconditions describe the expected results after the use case is completed successfully. The main series of steps outlines the primary actions to be taken, while alternate sequences of actions handle any changes from the main route due to errors or changes in user choices. By carefully describing these parts, a use case gives a complete view of the system's features which makes sure that stakeholders can understand the system.

Process Paragraph:

A use case begins when its preconditions are met like the user being registered and logged in. Then it shows the steps involved in completing the use case. These steps usually involve user inputs, system responses, and interactions with different user interfaces. During the process, the system might come across alternate routes of action, which are triggered by specific situations like user decisions or restrictions. If this happens then the system leaves the main path and enters an alternate route to fix the problem. Once the problem is solved the use case either goes back to the main course of action or stops if no more action is needed. The process ends when the use case reaches its postconditions which shows what the use case was trying to accomplish.












Use Case 1:
Name: Creating an event
Identifier: UC1
Description: This use case creates a sports or gym activity event on the application. It is essential because one of the main features of this application is for users to practice sports or gym activity together. The actors are the event organizers which are regular users who want to create an event.
Preconditions: The organizer is registered and logged in.
Postconditions: The event is created and visible to other users.
Basic Course of Action:
1. The use case begins when the organizer wants to create an event.
2. The organizer inputs event details, including name, date, time, location, and description into the system via UI01 Event   Creation Screen.
3. The system validates the event details.                               
[Alt Course A: Invalid Event Details]
4. The system creates the event and adds it to the list of available events.
5. The system informs the organizer that the event creation was successful via UI02 Event Confirmation Screen.
6. The use case ends.
Alternate Course A: Invalid Event Details
A.3. The system determines the event details are invalid.
A.4. The system informs the organizer of the issue via UI03 Error Message Screen.
A.5. The organizer corrects the event details.
A.6. The use case continues at Step 3 in the basic course of action.







Summary:
The use case "Create an Event" (UC1) demonstrates the procedure of creating an event through an application which allows event organizers to create activities and share them with users. Next, we will analyze the preconditions, the primary course of action, and the alternate course when event details are invalid.
To initiate the use case the organizer must be registered and logged into the application. Once the event has been successfully created, it will become accessible to other users which will satisfy the postconditions. This process will make sure that the organizer is able to easily create activities and share them with other users.
The primary course of action begins with the organizer entering event details such as name, date, time, location, and description, into the Event Creation Screen. The system then verifies this information. If the details are validated, the event is created and added to the available events list. Lastly, the organizer is notified of the successful event creation via the Event Confirmation Screen (UI02).
If the system finds the event details invalid, there will be an alternate course of action which will take over. The system alerts the organizer of the issue using the Error Message Screen (UI03), asking the organizer to correct the details. Once the information is fixed, the use case resumes at Step 3 in the primary course of action.
In conclusion, UC1 provides an easy way for organizers to create sports or fitness events without hassle. The application makes sure that events are correctly created and are accessible to other users, which will result in an easy user experience when an organizer needs to create an event or activity.














Use Case 2:
Name: Join an event
Identifier: UC2
Description: This use case allows a user to browse a list of events and join a specific event. It is an essential use case because the main feature of this application is for users to practice sports or gym activities by being able to join events. The actors are regular users on the platform who are looking to play sports or exercise in groups.
Preconditions: The user is registered and logged in and the event is available for joining.
Postconditions: The user is added as a participant of the event.
Basic Course of Action:
1. The use case begins when a user wants to join an event.
2. The user browses the list of available events on the system via UI04 Event Browsing Screen.
3. The user selects the desired event. 
[Alt Course B: User Decides Not to Join]
4. The system checks the event's availability and capacity. 
[Alt Course C: Event is Full or Unavailable]
5. The system adds the user as a participant of the event.
6. The system informs the user that they successfully joined the event via UI05 Event Joined Confirmation Screen.
7. The use case ends.
Alternate Course B: User Decides Not to Join
B.3. The user decides not to join any event.
B.4. The use case ends.
Alternate Course C: Event is Full or Unavailable
C.4. The system determines if the event is full or unavailable.
C.5. The system informs the user of the issue via UI06 Event Full or Unavailable Message Screen.
C.6. The use case continues at Step 2 in the basic course of action.



Summary:
Join an Event (UC2) is a use case showing how users can easily browse through a list of events and join a specific event. We will be covering the preconditions, primary course of action, and alternate courses when users decide not to join or when the event is full or unavailable.
The preconditions for this use case require the user to be registered, logged in, and the event to be open for joining. Once the user successfully joins the event, they are added as a participant, which will satisfy the postconditions. This use case makes sure that a user can participate in events.
The primary course of action begins with the user browsing the list of available events on the Event Browsing Screen (UI04). The user then selects their desired event. The system verifies the event's availability and capacity. If the event is available, the system includes the user as a participant and notifies them of the successful registration via the Event Joined Confirmation Screen (UI05).
In the alternate course B, if the user decides against joining any event, the use case ends. This alternate course shows how the application is flexible for the users by allowing them to browse through a list of events without forcing the user to join any event if they do not want to.
In the alternate course C, if the event is full or unavailable the system informs the user of the problem through the Event Full or Unavailable Message Screen (UI06). The use case then continues at Step 2 in the primary course of action, which will allow the user to continue browsing and select another event.
In summary, UC2 simplifies the process of participating in sports and fitness events by offering users a simple and easy experience. The application is very flexible, because it makes sure that users can quickly find and join events that match their interests and schedules, and are not forced to join an event that they do not want to participate in.

