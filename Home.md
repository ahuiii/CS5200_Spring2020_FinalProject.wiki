# Project Management Tool

## Data Model Descriptions
Our project is to design a Project Management system. This system can manage different projects, including checking, updating, and deleting the projects. This system helps users to efficiently manage their own work, promote the distribution and communication of tasks among team members, and the leaders can easily know the progress of the project at any time.
### * UML diagram
[https://github.com/ahuiii/CS5200_Spring2020_FinalProject/blob/master/Desktop/cs5200_Spring2020_FinalProject/Final_project.pdf](https://github.com/ahuiii/CS5200_Spring2020_FinalProject/blob/master/Desktop/cs5200_Spring2020_FinalProject/Final_project.pdf)

### * Video Link (we are figuring out how to deploy on the YouTube)
https://drive.google.com/file/d/1buTGyJows0db2TTFoXSK-m0W-WMitthl/view?usp=sharing

### * Data Model
**1. Users** : 

We have two user roles in our design: leaders and software engineers and all roles are inherited from users. 
* a. Leaders: CRUD projects, Assign projects to software engineers 
* b. Software engineers: CRUD projects, A software engineer could have many projects to do

**2.Admin:** : could manage all the users and domain objects.

**3.Domain objects**

We have three domain projects: Project and Team and Task.

**1)Project:**
A project has one Backlog and many projects tasks
A project could be assigned to many software engineers and an engineer could participate in many projects, which cause weak to weak relationships. Thus we use the team object as an association class and contains corresponding attributes. 

**2)Team:**
a team consists of one leader and multiple software engineers. 
A team is supposed to do one project

**3)Task:**
a project contains many tasks
a task has a project sequence. Thus, users could manage their works by setting the tasks as TODO or Done. 
a task has an attribute named priority. Users could set and switch the tasks’ priority like high, medium, low.
users could CRUD tasks in the project.

#### **4. Other Relationship representation**

Generalization: leaders and software engineers are inherited from users. 

Enumeration:  The attributes such as user type and Project Priority are Enumeration type.

Aggregation: Team and software engineers are aggregation relationships. Even if the team dissolved, all the engineers still stay.

Composition: Backlog and Project Task have a strong life dependency on the project. If the project is deleted, the backlog and tasks are all deleted.

### Accounts
**Admin**  chengchengliu226@gmail.com/123		        
**Leader** cl5306@nyu.edu/123
**Engineer** aaa@aa.com

## Testing
### Test Procedures

**1. database information:**
hostname: cs5200-spring2020-chengcheng.czghcon67pat.us-east-2.rds.amazonaws.com
username: ChengchengLiu
password: loveCC226
port: 3306

**2. run backend:** In the terminal navigate to the backend package
   * mvn clean install 

**3. run frontend:** In the terminal navigate to the backend package
   * npm install
   * npm start

**4. All API we create:** after running the backend you could open the link below and find all the API we created
http://localhost:8080/swagger-ui/index.html?configUrl=/v3/api-docs/swagger-config#/

## Requirement Testing
1. **A user-related to another user:**

Admin could assign other users as admin or users. If you log in as an admin, then you could click the user icon on the top of the heading and go to the user lists. You could click the “id” and go to the update page. On this page, the admin could change the user role. 

2. **A user searches for a list of domain objects that match criteria** The engineer can search for the project by projectName in the dashboard.

3. **A user views details of a particular domain object listed in the search results**
A user could search the project by name on the search bar on the project page. After typing the object’s name and the list would show the objects which have the same name.

4. **A user views all domain objects related to the user**
In the project dashboard, users could see the detail of the project. And they also could click “project board” to see and operate the related tasks in the project.

5. **A user views all other users related to the user** 
The user could see the list of team members in the project board

6. **A user-related to a domain object** 
A user can CRUD the project which he takes part in.

7. **A domain object related to another domain object** 
In the project dashboard, the user could click the “project board” button to go to the tasks page. And the users could find the related tasks in the projects. All the admin operations are in the user detail page. And only admin could see this page on the heading bar.

8. **An admin creates a user**
The admin can create the user in the user list page.

9. **An admin lists all users**
The admin can retrieve all the users after login as the Admin.

10. **An admin edits/updates a particular user**
the admin can edit/update a particular engineer or leader's information.

11. **An admin removes a user** 
Admin can delete all the users.


