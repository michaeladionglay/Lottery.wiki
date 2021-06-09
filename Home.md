# Welcome to the Lottery Scratch Off Helper Wiki!

### Purpose
The purpose of this wiki page is to introduce the following key design and validation work products that will help the project team measure success.  The following artifacts declare the design and success criteria required to produce customer satisfaction.
### * Project Application Architecture
### * Final Acceptance Testing Results
<br>

# Project Application Architecture

## Introduction
We have decided to create an android mobile application that helps empower the lottery players in illinois to understand the odds they are playing with each of their lottery positions.

## Scope
* Viewing and Selecting Games to Analyze from Illinois Website
* Viewing and selecting the type of unclaimed lottery tickets
* Filtering information 
* Managing Information from External Lottery Website

## Use Case Diagram
![use cases](https://github.com/michaeladionglay/Lottery/blob/main/Lottery-Helper-Use-Case-v1.png)


## Use Cases
In this section we analyze the actors use of the system.

#### View List of Games
* Extract the game list information from downstream data sources.

#### Select Game
* This use case defines the lottery game that a user will select via the mobile application to inquire game winning status of that specific lottery game.

#### Access Current Lottery Website Document Object Model
* This use case defines the required, included use cases, required to ensure the data from the lottery website is captured in managed correctly within the mobile application.

#### Manage Lottery Website Document Object Model
* This use cases screen scrapes the Illinois lottery website: https://www.illinoislottery.com/about-the-games/unpaid-instant-games-prizes.  This screen scrape gives the mobile application a document object model that holds the main data from the lottery website.

#### View Unclaimed Instant Tickets
* This use case filters out the Unclaimed Instant tickets from the Lottery Website document object model.


## Domain Model (High Level Software Design)
The purpose to this domain model is to design a data structure to hold the game lottery web site information in a manner that the MainActivity class can process and filter the data in response to product owner requirements.  This domain model does not hold the entire design of the application since it was specifically created to help solve the problem of packaging and processing the lottery data for the app.

![domain model](https://github.com/michaeladionglay/Lottery/blob/main/lottery-domain-model-v1.png)

#### Lottery Helper Main View
* This class represent the main android execution class that references the data model to extract lottery website data structures such as Game.

#### Lottery Website DOM Manager
* This class creates and delivers Game Interface data structures that hold either unclaimed Jackpot Prizes or unclaimed Instant ticket prizes data.

#### Game Interface
* The abstracted data structure that will be delivered through the Lottery Website  DOM Manager

#### Unclaimed Jackpot Prizes
* This is the class that holds the data from the lottery Website.  This class is required for Lottery Website DOM Manager to function.

#### Unclaimed Instant Ticket Prizes
* This is the class that holds the data from the lottery Website.  This class is required for Lottery Website DOM Manager to function.

# Quality Attributes of the Solution

### Decentralized Data Model.  
* Allows for Users to have their application behavior and data managed directly on the user's mobile phone.  If the user wishes to clear their data history, they can do it completely from the solution since the data object model is created within the mobile application instance.

### Light Weight Solution
* No cloud back office is required to run this application making it light weight and manageable by the user directly.  Data can be completely cleared by the user since the application holds their data directly on the mobile application device app directory.


### Transient Data - No Permanent Data
* Data for the application is transient and in memory and does not get stored on any data store.  The data resides only in memory.
<BR><BR>
# Final Acceptance Testing Results
This section defines the final acceptance testing that would be required to certify that we met our customer's expectations.

| Test ID | Name: Description | Pass Criteria | Test Result (Pass or Fail) | Comments|
| --- | --- |--- |--- |--- |
| T1 | **UI Logo**: Establish an acceptable app logo when application is loading| An Acceptable Logo Is Displayed while App loads | **PASS** | logo is clear and appears when app is loading |
| T2 | **UI Acceptable**: Is the user interface and experience easy and distinct for user.| UI objects are clear and distinct for user understanding | **PASS** | Clean interface with all elements being distinct and clear for the user |
| T3 | **Sort Games by Grand Prize**: Ensure the UI can sort games by grand prize (Top Grand)| When Games appear, user has ability to click on a UI component to allow user to sort by grand prize | **PASS** | UI objects fulfilled criteria |
| T4 | **Sort Games by Dollar Game**: Ensure the UI can sort games by $1, $2, $3, $5, $10, $20+ Games| When Games list appear, user has ability to click on a UI component to allow user to sort by $1, $2, $3, $5, $10, $20+ Games| **PASS** | UI objects fulfilled criteria |
| T5 | **Sort By All Games**: Ensure the Game list can be sorted to All games | When Games list is sorted by grand prize or dollar game it can be sorted to all games again | **PASS** | UI objects fulfilled criteria |
| T6 | **Refresh List**: Ensure the Game list can be refreshed | When Games appear, user is able to drag the screen down in a manner that refreshes the game list | **PASS** | UI drag down motion fulfilled criteria |
| T7 | **UI Performance**: Ensure the Game list loads under 4 seconds | Game List loads under 4 seconds | **PASS** | List loads fast |
| T8 | **UI Game Details**: Ensure the Game list detail page loads with information concerning Prize Amount, games printed and unclaimed.  | Game List detail page loads with needed data| **PASS** | game details data loaded correctly|
| T9 | **Back Button**: Back button that loads android home from main app page | Back button on app home page brings you back to android home  screen| **PASS** | Back button worked|
| T10 | **Game Detail Back Button**: Game Detail Back button that loads main app page | Game Detail Back button on game detail screen brings you back to lottery app main screen| **PASS** | Back button worked|



