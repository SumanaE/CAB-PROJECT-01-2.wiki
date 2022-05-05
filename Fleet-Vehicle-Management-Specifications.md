##  Problem Statement
The College of New Jersey has a goal of becoming Net Zero by 2040 and it is our goal to alter the fleet vehicle management in order to help the college get closer to its goal. To become Net Zero, the college must completely negate the amount of greenhouse gasses produced. While 2040 may seem a long way out, in reality if TCNJ would like to achieve their goals of becoming Net Zero in 2040, actions must be taken soon. The College of New Jersey has over 100 fleet vehicles in operation that are used around campus to support its staff. Some of the uses of the vehicles include maintenance vehicles for the TCNJ maintenance crew, police cars, vans for athletic teams, as well as golf carts that are used by different organizations and events on campus. Since most of these vehicles are engine powered and are fueled by gasoline, this can add up to a lot of money being spent on operating these vehicles. Not only that, but these vehicles are contributing to TCNJ’s greenhouse gas emissions. Our proposal to change this is to build a model that allows the user to compare and contrast the differences between vehicles in the model to determine what the overall effects of the change would have on the fleet vehicles.
## Objective of the Model
- Build a user-friendly interface that gives the user control to execute commands that bring up a vehicle of his own wishes that would then provide the user with information regarding the vehicle's cost and emission data.
- Allow administrators to edit the fleet, and view the impact of any changes.
- Provide an easy way for users to view vehicle fleet information such as emissions and the percentage of electric vehicles.
- Provide a tool for creating the most optimal vehicle fleet possible.
##  Desired End Product
The desired end product is a database that uses the FIFO method to replace the old vehicles with new vehicles. The database will also allow for the admin to manually choose a specific vehicle to replace if they would like to. The database will have specific dropdowns where the admin can select the year, make, and model of vehicles. Once a certain vehicle is selected, the admin will then be able to access numerous data about the vehicle, such as how many miles per gallon the vehicle gets, how much emissions it releases, the life expectancy, etc. This is important because the admin will be able to see if the vehicle is environmentally friendly as well as when it is time for a vehicle to be retired, and what type of vehicle would be the best replacement. Obviously, different departments will need different vehicles to complete their tasks, so this database will help find the best replacement. Non admins will be able to access the database as well, and view important statistics regarding the vehicle fleet’s impact on the environment.
##  Research and Data
- Being able to look at the entire workings of TCNJ’s Fleet Vehicle Management System would’ve been the best option to make decisions for TCNJ’s fleet. However, with the data we’ve been given, we can make informed decisions as well. The research we plan to conduct involves, primarily, the Vehicle Fleet CAB spreadsheet as that is where our base information on TCNJ’s fleet comes from. Researching this topic and possible improvements will lead to us asking questions such as: What vehicles are currently in the fleet, what fuel source do said vehicles use and how costly is it, financially and environmentally. Also, the chance of looking at any previously proposed and trying to integrate any relevant information and suggestions.
- As for the Data we will be including, it sits along the same lines of our research questions. Taken into account will be several factors like the initial cost of purchasing the vehicle and the maintenance costs for repairs, tires, battery, transmission, and the like. Perhaps one of the most significant data entries will be the fuel type, usage, cost, and environmental effects.
##  Other Similar Systems / Approaches That Exist
Colleges use many similar systems and there are other approaches that exist that are similar to ours. One method that some colleges use is a sort of GPS fleet tracking system. Fleet management software such as this ensures that vehicles are where they are supposed to be and serve their correct purpose. This is similar to our idea because we want to only use vehicles that are helping our campus and decrease the amount of money spent on maintenance. This idea prioritizes that vehicles are doing what they were purchased to do; however, our idea focuses more on reducing the number of fleet vehicles by retiring vehicles that were purchased before 2006. 
Many college campuses have on site maintenance facilities to keep their fleet vehicles running properly. Smart maintenance is something that is becoming more popular. Features such as Zubie Smart Maintenance allow fleet managers to track vehicles, schedule maintenance, and pay for maintenance and vehicle expenses. This helps keep track of each vehicle’s service requirements. There already is an existing system for fleet vehicle management at TCNJ. They have started to utilize golf carts more and the fleet vehicle excel illustrates that TCNJ has future plans to buy more electric vehicles. Our module will add to this by retiring vehicles that were purchased prior to 2006 and overall reducing the number of fleet vehicles at TCNJ.
##  Performance
The database will contain the records of every fleet vehicle used by TCNJ. The GUI will have boxes to fill out the year, make, and model of the new vehicle being added to the fleet. The database will suggest the oldest vehicle on file to be replaced, but the user will be able to choose any other vehicle in the fleet if need be. The database will also display statistics such as the percentage of electric vehicles in the fleet, as well as any other attributes found useful for improving TCNJ’s carbon footprint. Overall, the database will serve as easy access to information regarding the college’s fleet vehicles and how they affect the environment.
##  Security
In terms of security, repositories created on GitHub will be restricted to private instead of public visibility. Making a repository private eliminates an open source project, where the source code cannot be modified and changed by anyone for any other purpose. Since the repositories will be in private visibility, all the files related to the project will only be accessed by the group members and all the modifications and updates of the source code will only be viewed by the shared members, which makes it safe and secure. After the project is completed and departed from Github to the TCNJ facilities, we will ensure that the user interface (software) is restricted to authorized TCNJ users only. If restriction is possible to implement through database queries, then we will proceed with this proposal. Otherwise, we have to restrict access through the source code we develop. Therefore, no unauthorized users can access the database or retrieve the information.
##  Backup and Recovery
For each portion of our project, we will be uploading our information to the open-source application known as GitHub. In the case that our information is damaged or destroyed, it is important for there to be a backup in order to recover whatever is lost.  Therefore, we also plan on uploading all of our codes and overall information to alternative open source platforms.  Examples of these include GitLab and Google Cloud Source Repositories.  This would allow for the group to recover any lost information without having to start entirely over from the beginning of the process.
##  Technology and Concepts
For the Fleet Vehicle Management project, some of the database concepts that will be used are Entity-Relationship diagrams. An ER diagram is a visual representation that displays the relationships between several entities, also known as tables, in the database. Each entity has specific characteristics, known as attributes, that will store the information about a particular entity. For instance, in our project, a vehicle is an entity; the attributes are color, license number, manufacturing date, etc., An ERD diagram tool- Lucidchart, will be used to construct the ER diagrams to showcase the design of our database application. Also, PostgreSQL database will serve as a platform to write SQL queries. With the use of these queries, data stored in the database can be accessed and manipulated with the use of SQL commands as per the requirements. As for the implementation of the web-based interface, the Python programming language will be used to integrate all the SQL queries into user-interface. As the sample Flask code is already being provided, we will use it as a sample to write the Python programming language to develop the web application.

## User-Interface
UI uses dropdown menu option to allow the user to choose data and retrieve respective information
![Screen Shot 2022-05-05 at 6 03 06 PM](https://user-images.githubusercontent.com/98782288/167032903-d1d21555-0dd5-4cb2-ab01-fe748b1d81b8.png)

![Screen Shot 2022-05-05 at 6 03 51 PM](https://user-images.githubusercontent.com/98782288/167032949-acef57f6-1b95-4900-8ae8-4b18f75fd399.png)

![Screen Shot 2022-05-05 at 6 04 19 PM](https://user-images.githubusercontent.com/98782288/167033007-29eac295-cdfe-45f6-967e-98422cde3f70.png)

![Screen Shot 2022-05-05 at 6 04 44 PM](https://user-images.githubusercontent.com/98782288/167033040-de912db4-e8c0-4d8e-844a-c4a2b7388c12.png)

![Screen Shot 2022-05-05 at 6 05 01 PM](https://user-images.githubusercontent.com/98782288/167033067-448a1423-02f4-4288-bcaf-d14112542827.png)

## Stage IIa Initial Draft link:
[initial draft](https://github.com/TCNJ-degoodj/cab-project-01-2/blob/main/doc/2a/ACC%2BCSC%20Fleet%20Management%20Project.pdf)

## Stage IIa PowerPoint link:
[Powerpoint](https://github.com/TCNJ-degoodj/cab-project-01-2/blob/main/doc/2a/Fleet%20Vehicle%20Management.pdf)

## Stage IIa QuadChart link:
[QuadChart](https://github.com/TCNJ-degoodj/cab-project-01-2/blob/main/doc/2a/Stage%20IIa%20QuadChart.png)

## Stage IIb Final Draft link:
[Final Draft](https://github.com/TCNJ-degoodj/cab-project-01-2/blob/main/doc/2b/ACC%2BCSC%20Fleet%20Management%20Project%20Specifications.pdf)

## Stage IIb QuadChart link:
[QuadChart](https://github.com/TCNJ-degoodj/cab-project-01-2/blob/main/doc/2b/Stage%20IIb%20QuadChart.png)

## Stage IIb User Access Diagram link:
[User Access](https://github.com/TCNJ-degoodj/cab-project-01-2/blob/main/doc/2b/User%20Access%20Diagram.png)

## Stage IIb Admin Access Diagram link:
[Admin Access](https://github.com/TCNJ-degoodj/cab-project-01-2/blob/main/doc/2b/Admin%20Access%20Diagram.png)

## Stage III Vehicle ER Diagram:
[ER Diagram](https://github.com/TCNJ-degoodj/cab-project-01-2/blob/main/doc/doc%203/Vehicle%20ER%20Diagram.pdf)

## Stage III Relational Schema:
[Schema](https://github.com/TCNJ-degoodj/cab-project-01-2/blob/main/doc/doc%203/Database%20Schema.pdf)

## Stage III Database Model:
[Database Model](https://github.com/TCNJ-degoodj/cab-project-01-2/blob/main/doc/doc%203/Database%20Model%20Document.pdf)

## Mid-Semester Project Presentation:
[Mid-Semester Powerpoint](https://github.com/TCNJ-degoodj/cab-project-01-2/blob/main/doc/doc%203/ACC%2BCSC%20Mid%20Semester%20Project%20Presentation.pdf)

## Mid-Semester Report:
[Report](https://github.com/TCNJ-degoodj/cab-project-01-2/blob/main/doc/Mid_Semester%20Work/ACC%2BCSC%20Mid%20Semester%20Project%20Report.pdf)

## Stage 4 BCNF Normalization
[BCNF](https://github.com/TCNJ-degoodj/cab-project-01-2/blob/main/doc/doc%204/BCNF%20.pdf)

## stage 4 Database Design
[Database Design Doc](https://github.com/TCNJ-degoodj/cab-project-01-2/blob/main/doc/doc%204/Database%20Design.pdf)

## Stage 5A
[Creating Tables](https://github.com/TCNJ-degoodj/cab-project-01-2/blob/main/doc/Stage%205a/SQLTables.pdf)

[SQL Queries](https://github.com/TCNJ-degoodj/cab-project-01-2/blob/main/doc/Stage%205a/SQLCommands.pdf)

## Stage 5B
[App.py](https://github.com/SumanaE/CAB-PROJECT-01-2/blob/main/src/Stage%205B%20Final%20Draft%20of%20UI/app.py)

[My-Form.html](https://github.com/SumanaE/CAB-PROJECT-01-2/blob/main/src/Stage%205B%20Final%20Draft%20of%20UI/templates/my-form.html)

[My-Result.html](https://github.com/SumanaE/CAB-PROJECT-01-2/blob/main/src/Stage%205B%20Final%20Draft%20of%20UI/templates/my-result.html)

## Stage 6
[Final-PowerPoint-Presentation](https://github.com/SumanaE/CAB-PROJECT-01-2/tree/main/doc/Stage%206)




