Table of Contents
•	1. Introduction

o	1.1 Business purpose

o	1.2 Business scope

o	1.3 Business overview

o	1.4 Definitions

o	1.5 Major stakeholders

•	2. References

•	3. Business management requirements

o	3.1 Business environment

o	3.2 Mission, goals, and objectives

o	3.3 Business model

o	3.4 Information environment 

•	4. Business operational requirements

o	4.1 Business processes

o	4.2 Business operational policies and rules

o	4.3 Business operational constraints

o	4.4 Business operational modes

o	4.5 Business operational quality

o	4.6 Business structure

•	5. Preliminary operational concept of proposed system

o	5.1 Preliminary operational concept 

o	5.2 Preliminary operational scenarios

•	6. Other preliminary life-cycle concepts

o	6.1 Preliminary acquisition concept

o	6.2 Preliminary deployment concept

o	6.3 Preliminary support concept

o	6.4 Preliminary retirement concept

•	7. Project Constraints

•	8. Appendix

o	8.1 Acronyms and abbreviations



List of Figures:
Figure 1. Wireframe for user interface navigation (open pdf link in 2. References)


List of Tables:
No tables present.








# Business Requirements Specification (BRS) for Local Sports and Gym Activity Planning Social Application Meetup

Revision #1

# 1. Introduction
## 1.1 Business Purpose:

The purpose of this Business Requirements Specification is to document the specific requirements for the development of a new web application intended to aid Homeland Security Investigations in their mission against human trafficking. This application will automate the process of gathering and organizing critical information from open-source websites, particularly focusing on the Property Appraiser, Tax Collector, and Clerk of the Court sections. The document aims to describe the scope of the project, identify the major stakeholders, and provide an overview of the operation and its environment. It will cover the functionality that allows Clint's team to upload data into the program, initiating the web crawling/scraping process to extract relevant information. This project is principally targeting the counties of Lee, Collier, Charlotte, Hendry, and Glades, aiming to expedite the recovery of resources and enhance criminal analysis efficiency for the Homeland Security Investigations team, while offering students invaluable hands-on experience in translating theoretical knowledge into practical, societal solutions.

## 1.2 Business Scope:

The project aims to design a web application to assist Homeland Security Investigations in identifying individuals involved in human trafficking. The application will automate the gathering and organization of crucial information from open-source websites, specifically focusing on the Property Appraiser, Tax Collector, and Clerk of the Court sections. Additionally, this project seeks to support the DHS team by allowing data uploads to initiate a web-scraping process for extracting relevant information. The targeted counties, in priority order, are Lee, Collier, Charlotte, Hendry, and Glades. The application will facilitate a faster recovery of resources, enhance criminal analysis efficiency, and provide a real-world application challenge for the students involved.

## 1.3 Business Overview:

Homeland Security Investigations (HSI) is a critical arm of the U.S. Department of Homeland Security, dedicated to investigating criminal activities, including human trafficking. The mission of HSI is to protect the United States and uphold public safety by targeting the people, money, and materials that support illegal activities. The operations environment involves working closely with other federal, state, local, and international agencies to ensure a unified effort in combating criminal networks. This particular project arises from the need to enhance HSI's efficiency and effectiveness in gathering crucial information related to human trafficking from open-source websites. While the project introduces a web application as a tool for assisting HSI, the overarching objective remains rooted in aiding the broader mission of ensuring public safety and justice.

## 1.4 Definitions:

Web Application: A software application accessed through web browsers over a network, designed to automate the process of gathering and organizing information from open-source websites for Homeland Security Investigations.

Web Scraping: The automated process of visiting, exploring, and extracting data from websites to gather relevant information.

User Interface: The space where interactions between humans and the web application occur, enabling the upload of data and initiation of the web crawling/scraping process.

User Experience (UX): The overall experience of a user when interacting with the web application, including ease of use, satisfaction, and the efficiency of the data retrieval and organization process.

Cloud Server: A virtual server that operates in a cloud computing environment, used for hosting the web application and managing the data processing and storage.

## 1.5 Major Stakeholders:

Project Sponsor/Manager: Clinton A Thompson, a Criminal Analyst from Homeland Security Investigations, is both the sponsor and the project manager overseeing the entire project to ensure it aligns with the mission of combating human trafficking and adheres to the project timeline, budget, and resources.

Development Team: The Development Team consists of Carlos Medina, Dirk Johnson, Caleb Blackburn, and Angel Santiago Lopez, who will be responsible for the development and implementation of the web application. This includes creating the web scraping processes and the user interface that allows data upload and extraction of relevant information from targeted open-source websites.

End-users: The primary end-users will be Clinton A Thompson and other analysts from the Department of Homeland Security Investigations who will utilize the web application to automate the process of gathering and organizing crucial information for human trafficking investigations.

# 2. References (left off here)
(1) https://github.com/CarlosM239Org/ArthrexProject/blob/main/Use%20Cases%20and%20Wireframe%20Diagram.pdf     

(2) IEEE Computer Society. (2014). SWEBOK: Guide to the Software Engineering Body of Knowledge: Chapter 1 Software Engineering Overview. IEEE Standards 
    Association.

(3) ISO/IEC/IEEE. (2018). Systems and software engineering -- Life cycle processes -- Requirements engineering (ISO/IEC/IEEE 29148:2018). 
    https://ieeexplore.ieee.org/document/8450520

(4) ISO/IEC/IEEE. (2018). Systems and software engineering -- Life cycle processes -- Requirements engineering (ISO/IEC/IEEE 29148:2018) -- Part 2: 
    Guidance for the application of ISO/IEC/IEEE 29148 (ISO/IEC/IEEE 29148-2018). https://ieeexplore.ieee.org/document/8450521


# 3. Business Management Requirements

## 3.1 Business Environment:
The project operates under the auspices of Homeland Security Investigations (HSI), a principal entity focused on various criminal activities, including human trafficking. While the environment is marked by the urgency and precision of information required for investigative actions, the operations must also adhere to federal laws and regulations concerning data gathering and privacy.

## 3.2 Mission, Goals, and Objectives:

The mission of this project is to assist Homeland Security Investigations by identifying assets tied to individuals involved in human trafficking. The primary goals and objectives include:

Automating the process of gathering and organizing asset-related information from open-source websites based on the list of names provided by HSI.
Enhancing the efficiency of asset analysis through structured data.

## 3.3 Business Model:
The project operates in collaboration with Homeland Security Investigations, and the development team. The focus is on creating a web application that assists criminal analysts in efficiently locating assets tied to names flagged for involvement in human trafficking.

## 3.4 Information environment:
The project harnesses advanced web scraping tools and cloud computing technologies. The web application is designed to allow HSI analysts to input specific names, triggering a web scraping process that extracts asset-related information from targeted open-source websites. The goal is to provide an efficient, structured, and accurate data gathering tool for HSI in their investigative undertakings.

# 4. Business Operational Requirements
## 4.1 Business Processes:
Upon receiving the list of names from Homeland Security Investigations, the web application allows analysts to input these names. The system then initiates the web scraping process, extracting relevant asset information from open-source websites. The application organizes this data for easy analysis, streamlining the process of identifying assets tied to individuals flagged for human trafficking involvement.

## 4.2 Business Operational Policies and Rules: (left off here)

Business Rules:

1.
The software application must provide real-time notifications to keep users updated about their events and activities. The purpose of the notifications is to provide users with up-to-date information about their events and activities. The notifications should be customizable and easy to manage. The application should be able to send notifications in real-time to users' devices.

Business Requirements:

1.1
When an event is created or updated, the notification system must send a real-time notification to the event creator and participants on their registered devices, informing them of the changes made to the event. The notification message should include the name of the event, the date and time of the event, and the type of change made. This requirement is needed to keep users informed about changes made to events they are interested in, which helps them plan their schedules more effectively and reduces the risk of missed events or misunderstandings.

1.2
The user interface must allow users to customize their notification preferences, specifying the types of notifications they wish to receive, the frequency of notifications, and the devices on which notifications should be sent. Users should also have the option to mute notifications or turn them off completely. This requirement is needed to give users control over their notification settings, allowing them to receive only relevant notifications and reducing the risk of notification overload or user frustration.

1.3
When a notification is sent, the notification system must ensure that it complies with all relevant privacy laws and regulations. The system should also encrypt sensitive data to protect it from unauthorized access or theft. This requirement is needed to ensure that users' privacy is protected and that their sensitive information is not compromised or misused. Compliance with privacy laws and regulations is also necessary to avoid legal consequences.

1.4
The notification system must be able to handle a large volume of notifications without any delay or interruption. The system should be scalable, allowing it to accommodate an increasing number of users and events. This requirement is needed to ensure that notifications are sent promptly and reliably, even during peak usage times. A reliable and scalable notification system is essential for user satisfaction and engagement.

1.5
The user interface must display notifications in a clear and concise manner, allowing users to quickly and easily view and manage their notifications. Users should also be able to filter notifications based on specific criteria, such as event type or date. This requirement is needed to ensure that users can quickly and easily access their notifications and that the notifications are organized in a manner that is easy to understand. An intuitive and user-friendly notification interface is necessary for good user experience and engagement.

1.6
The notification system must be reliable and secure, ensuring that notifications are sent only to the intended recipients and are not intercepted or manipulated by unauthorized parties. The system should also be able to detect and respond to any errors or failures in the notification process, such as delivery failures or network errors. This requirement is needed to prevent unauthorized access or manipulation of notifications, which can lead to security breaches or other undesirable outcomes. A reliable and secure notification system is necessary for user trust and confidence in the application.


Also the company will ensure that all events and activities listed on the Meetup application comply with relevant regulations and policies. This includes policies regarding safety, legal requirements, and user-generated content. The company will also have a system in place to moderate user-generated content to prevent inappropriate or offensive content from being posted on the platform.

## 4.3 Business Operational Constraints:

The Meetup application must be user-friendly and accessible to a wide range of users, including those with disabilities. It should also be compatible with various mobile devices and operating systems. The application must be able to handle a large amount of users and events without experiencing downtime or significant slowdowns.

## 4.4 Business Operational Modes:

The Meetup application will be available 24/7 to allow users to plan events and activities at any time. The application should also provide real-time notifications to keep users updated about their events and activities. In addition, the application should be able to handle offline usage, allowing users to access previously viewed events and activities without an internet connection.

## 4.5 Business Operational Quality:

The Meetup application must be reliable and secure, with minimal downtime and data loss. It should also be fast and responsive to provide a seamless user experience. The application should have a high level of performance, with quick load times and smooth navigation. The platform must also ensure the privacy and security of user data by implementing appropriate data protection measures.

## 4.6 Business Structure:

The company will have a hierarchical structure with a Project Sponsor, Project Manager, Development Team, Marketing Team, and End-users. The structure should ensure efficient collaboration and communication between the different teams to deliver a high-quality product. The company will also have a system in place to collect user feedback and suggestions to continuously improve the Meetup application.

# 5. Preliminary Operational Concept of Proposed System
## 5.1 Preliminary Operational Concept:
The Meetup mobile application will provide users with an easy-to-use and efficient platform for planning and organizing sports group activities and gym activities. The application will enable users to create events, invite others, and manage activities related to their interests in a more streamlined and effective manner. The software will also enable the company to increase its user base, monitor key performance indicators, and make informed decisions to enhance the user experience.
## 5.2 Preliminary Operational Scenarios:
The software application will let users to create events, invite others, and organize activities related to a wide range of sports group activities and gym activities. Users will also be able to search for events and activities in their local area based on different parameters such as location, date, and type of activity. The types of activities that users can create and participate in will include popular sports such as soccer, football, basketball, and baseball, as well as gym workouts and fitness classes.

# 6. Other Preliminary Life-Cycle Concepts
## 6.1 Preliminary Acquisition Concept:
The Meetup mobile application will be developed in-house by the Development Team, using a standard software development life cycle process that includes requirements gathering, design, development, testing, and deployment. The development process will be overseen by the Project Manager (Kyle), who will work closely with the Development Team to ensure that the project is completed within the allocated budget and timeline.
## 6.2 Preliminary Deployment Concept:
The software application will be deployed on mobile devices such as smartphones and tablets. The deployment process will follow standard procedures for releasing a mobile application on various app stores, including Apple App Store and Google Play.

## 6.3 Preliminary Support Concept:
The company will provide technical support to users of the software application. The support services will include addressing user queries, resolving issues, and providing guidance on how to use the application effectively.

## 6.4 Preliminary Retirement Concept:
The Meetup mobile application will be retired when it is no longer affordable or viable to maintain and support it. The retirement process will include contacting users and providing them with alternative options to continue using similar applications.


# 7. Project Constraints
The development of the Meetup mobile application will be constrained by several factors, including the available budget, timeline, and resources. The project team will need to ensure that the project is completed within the allocated budget and timeline, while also ensuring that the necessary resources are available for the development, testing, and deployment of the software application. In addition, the team will need to consider any regulatory requirements and standards that must be adhered to during the development process.

# 8. Appendix
## 8.1 Acronyms and Abbreviations
GUI: Graphical User Interface
UX: User Experience

The supplementary section of the document contains definitions for the acronyms and abbreviations used in the Business Requirements Specification. Its purpose is to establish uniformity in the language used throughout the document and to enhance comprehension of the requirements and specifications by all project participants. By providing clear definitions of technical terms, the section aims to ensure effective communication and reduce the likelihood of misunderstandings or discrepancies in the project.

