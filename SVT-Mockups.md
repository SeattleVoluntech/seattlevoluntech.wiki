## Mockups
The following images represent the initial, mobile-oriented mockups for the Seattle Voluntech project. 

### Landing Page
Visitors land on this page when they navigate to the seattle voluntech website. Basic index page. 

**Mobile Mockup**

![mobile landing mockup](https://github.com/SeattleVoluntech/seattlevoluntech/blob/master/svt-mocks/landing_page.png)


### Registration Page
A visitor who would like to register as a business who needs help or a tech volunteer who would like to help can navigate to the Registration Page from the Landing Page. 

**Mobile Mockup**

![mobile registration mockup](https://github.com/SeattleVoluntech/seattlevoluntech/blob/master/svt-mocks/registration_page.png)


### Login Page
A visitor who has previously registered as a business or a volunteer for the Seattle Voluntech page can navigate to the Login Page from the Landing Page to get to their profiles and other protected platform functionality. 

**Mobile Mockup**

![mobile login mockup](https://github.com/SeattleVoluntech/seattlevoluntech/blob/master/svt-mocks/login_page.png)

### Business Profile Page
A business visitor will see the Business Profile Page after logging into the platform. On this page, a user can take the following actions: 

View & Edit: 
* Business Name
* Account Email Address
* Open Projects
* Completed Projects

Project Lifecycle:
* Open new Project
* Complete Open Project
* Delete Open Project

Other Options:
* Close Account

**Mobile Mockup**

![Business Profile Page](https://github.com/SeattleVoluntech/seattlevoluntech/blob/master/svt-mocks/profile_page_business.png)


### Volunteer Profile Page
A volunteer visitor will see the Volunteer Profile Page after logging into the platform. On this page, a user can take the following actions: 

View & Edit: 
* Volunteer Name
* Account Email Address
* Open Selected Projects
* Completed Selected Projects
* Closed checklist of skills (frontend, backend, full stack, design)

Other Options: 
* View Open Projects (open_projects page)
* Close Account

**Mobile Mockup**

![Volunteer Profile Page](https://github.com/SeattleVoluntech/seattlevoluntech/blob/master/svt-mocks/profile_page_volunteer.png)

### Projects Page
Any visitor to the Seattle Voluntech platform should be able to view the Projects Page (three user types: 1. anonymous (no login), 2. logged in - volunteer, and 3. logged in - business). A user's view of the projects page is dependent on the user type. 

*1. anonymous (no login) user*
* An anonymous user can navigate to the Projects Page from top navigation
* On the Projects Page, a anonymous user can see a list of all open projects
* An anonymous user can select a project to view project details 

*2. logged in business user*
* A business user can navigate to the Projects Page from top navigation or Business Profile Page
* On the Projects Page, a business user can see a lit of all open projects
* A business user can select a project to view the Project Detail Page
```python
if projects owned by business user:
    a business user can edit the Business Detail Page
else: 
    a business user can view the Business Detail Page
```

*3. logged in volunteer user*
* A volunteer user can navigate to the Projects Page from top navigation or Volunteer Profile Page
* On the Projects Page, a volunteer user can see a lit of all open projects
* A volunteer user can select a project to view the Project Detail Page
* From the Project Detail Page, a volunteer user can click "Select Project" button to opt into the project. 

**Mobile Mockup**

![Project Page Mockup](https://github.com/SeattleVoluntech/seattlevoluntech/blob/master/svt-mocks/projects_page.png)

### Project Detail Page - Anonymous
An anonymous (no login) user sees the most limited version of the Project Detail Page. Anonymous users can only view Project Details. 

**Mobile Mockup**

![Project Detail - Anonymous Mockup](https://github.com/SeattleVoluntech/seattlevoluntech/blob/master/svt-mocks/project_detail_page_anon.png)

### Projects Detail Page - Volunteer
A volunteer user who selects a Project from the Projects page will see a unique version of the projects page. The volunteer user can "select" a project from projects page. This "selection" sends a message to the project owner indicating the volunteer's interest and provides the business contact information for the volunteer. 

**Mobile Mockup**

![Project Detail - Volunteer Mockup](https://github.com/SeattleVoluntech/seattlevoluntech/blob/master/svt-mocks/project_detail_page_vol.png)

When a volunteer user selects the project, the project owner is notified and volunteer user is directed to a confirmation page. 

**Mobile Mockup**

![Project Selected Mockup](https://github.com/SeattleVoluntech/seattlevoluntech/blob/master/svt-mocks/project_selected.png)

### Projects Detail Page - Business
A business user who selects a Project from the Projects page will see a unique version of the projects page. The business user can "edit" an *owned* project from projects page. 

**Mobile Mockup**

![Project Detail - Business Mockup](https://github.com/SeattleVoluntech/seattlevoluntech/blob/master/svt-mocks/project_detail_page_biz.png)

When a business user selects edit, the user will see the Project Edit Page

**Mobile Mockup**

![Project Edit Mockup](https://github.com/SeattleVoluntech/seattlevoluntech/blob/master/svt-mocks/project_page_create_edit.png)
