## Description 

As a first step as a developer, I wanted to develop a simple program using the knowledge I have studied. As I was thinking about what would be suitable for the first development project using my own time, not the projects needed for schools or businesses, I thought it would be fun to build my self-introduction page. It's a simple single-page configuration, but I thought it was a very appropriate development because I had to use both front-end and back-end functions, also it is required to use a database that was essential for page maintenance as well.

## Features

### Backend
* **Node**: A key framework for building servers, it is useful for small page development and good compatibility with the database. 
* **MongoDB**: It is a NoSQL database, and convenient to organize a schema.
* **NPM**: It stands for Node Package Manager, it allows me to manage my packages' version control, dependencies easily.

### Frontend
* **Angular**  It was used to do component-based frontend programming, examining RxJS. 
* **Bootstrap** For better UI/UX supplement

## Develop Environment

For the efficient development of this program, I will use the following program.

Programming language and language version 
* FrontEnd Angular 9.1.12
* BackEnd Node 10.16.0

Integrated Development Environment Visual Studio Code, Version: 1.45.1

Test tools to use (for unit, integration, and system testing): Karma

Operating system MacOS Catalina Version 10.15.3 used for development and deployment

Deployment Strategies - How to Prepare and Distribute the Final Products. Github with Travis CI

User interface library : BootStrap

Database : MongoDB shell version v4.2.7

## Requirements
**MVP Features** 
* MVP_WebPage: This program required to provide a single web page. 
* MVP_LoginService: This program could give page master to login service. 
* MVP_CRUD_DB: This program allows the manager to do CRUD functions for the maintenance of this web page.

**Non-MVP Features**
* NM_ContactService Contact Service: This program might be able to send an e-mail to the administrator without login.
* NM_PBoard Public Board: Public boards and writing functions can be provided for those who want to write on bulletin boards.

**Functional Requirements**

* FR_CRUD As I am a manager, I would like to access manage mode to modify the web page. 

* FR_Login As I am a manager, I would like to use the login page to enter manage mode.

* FR_Graphic As I am a user, I would like to see a web resume page on the internet. 

**Non-Functional Requirements**

* NFR_DesignFinish It should support cross-platform.

* NFR_PageSetup It would be looking nice, clean web page. 

## Tasks_Table

| Tasks Identifiers  | Task name             | Effort estimate | Duration (in days) | Dependencies on other tasks |
|--------------------|-----------------------|-----------------|--------------------|-----------------------------|
| MVP_WebPage        | FrontEnd_Design       | 3 days          | 6 days             |                             |
| MVP_LoginService   | LoginService_Auth     | 2 days          | 4 days             |                             |
| MVP_CRUD_DB        | Board_CRUD            | 3 days          | 6 days             |                             |
| NM_ContactService  | Setup Mailing Service | 2 days          | 2 days             |                             |
| NM_PBoard          | Public-Use-Board      | 3 days          | 3 days             |                             |
| FR_CRUD            | Board_modifying       | 3 days          | 3 days             | MVP_CRUD_DB                 |
| FR_Login           | Manager_Login         | 2 days          | 4 days             | MVP_LoginService            |
| FR_Graphic         | FrontEnd_Framework    | 2 days          | 4 days             | MVP_Webpage                 |
| NFR_DesignFinish   | Framework_Finish      | 1 day           | 2 days             | MVP_Webpage                 |
| NFR_PageSetup      | ConnectingWorks       | 3 days          | 5 days             | MVP_CRUD_DB,LoginService,   |


## Gantt Chart 
![](https://github.com/HoneyHyunny/Resume/blob/main/Screen%20Shot%202020-10-16%20at%202.20.55%20AM.png)

[[https://drive.google.com/file/d/1M5TKT1_dqZSm339OXd7GqumtTIeRLLwZ/view?usp=sharing]]




