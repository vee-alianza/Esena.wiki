# Splash Page
As an unregistered user, I want to be able to see the sign up links, login links, and demo user options in the navigation bar, as well as a summary feature / about.
* I would like to be informed about what the application generally is and any previews of its features before signing up

# Authentication and Setup
* Replace default README File

* As a Project Manager, I want to see a completed README file
  * So that I can understand more about the application
* Acceptance Criteria:
  * Readme is located at the root of the project, the file has been updated with the info from the wiki. 

* Replace default favicon file
* As a project manager, I want to see an updated favicon
  * So that I can easily identify the application in the list of tabs
* Acceptance Criteria
  * Favicon has been updated from the default icon provided by the project starter, with Esena's logo

### Sign Up
As an unregistered user, I want to be able navigate to the sign up route to register for an account
* I would like to input my full name, email address, password, and confirm password
   * The website should log me in upon successful registration
      *Website should inform me of any validation errors
* Acceptance Criteria:
   * When the new user is on the /signup page:
      * A Sign-Up button is displayed on the navigation bar when the user is not logged in
      * Upon clicking the “Sign Up” button, the user is redirected to 
	

### Log In
As a registered user, I want to be able to be authenticated into the application by logging in
* I would like to enter my email address and password into the log in page
   * Website should log me in upon successful login
   * Website should inform me of any validation errors

### Demo Login
As a demo user, I would like to be authenticated without having to register or log in, by clicking a demo user button, which is clear and visible in the navigation bar.
* I should be able to have full access to all features (as appropriate) 

### Log Out
As an authorized user, I would like to be able to log out of the application, so that I can ensure that my information and projects are secure.
* I should be able to log out by pressing a button in the navigation 
   * Website should redirect me to the splash page upon successful completion
   * I should not be able to access any features until logging in again

# Side Navigation Bar
As a User, I want to see a side navigation bar at the side of the page, that persists across all views
* So that I can easily navigate around the website
* The side navigation bar will contain 
  * Home Page
  * My Projects
  * My Tasks
  * My Calendar
  * Log Out button (under the divider)
  * About (button at the bottom)

# Teams
### Create Team
As an authorized user, I should be able to create a team at the project creation.
* I will be able to add teammates by email address to my project. As the project owner, I will be the only one that can add or delete teammates from my project
   * Upon successful creation of project, the team is created
* Acceptance Criteria: 
   * There should be one input field in the project creation form that allows me to search and add team members
     * You can submit any number of teammates in that field by adding their email address
     * The search box will be a dynamic search that displays matching users from our available users state
       * If no users exist from the search, there will not be a user available to select (“No user found”) and the submit button is disabled
     * Upon searching and selecting team member, there is a div/ul above the search input box that displays the team member

### View Team
As an authorized user, I can see the team members under the project (public projects only) overview, or the projects I am assigned to.
* Under a project, I can see the team members listed by full name
   * I can click on the full name and navigate to that user’s profile page
* Acceptance Criteria:
   * On the project overview tab, we can see the project members listed by Full Name
      * Project member names are clickable to view profiles

### Update Team
As the team / project owner, I can invite new people or remove team members from the team.
* To edit the team, I should be able to navigate to the project overview page and invite new members and delete members
   * I can only delete other members off the team, not myself
* Acceptance Criteria:
  * Project overview page, where it shows the team members, has an option to edit the team. There, the Project Owner is able to add members with the search input bar and delete members by clicking on the “X” buttons by their names

### Delete Team
As the team / project owner, if I delete the project, the team is deleted.
	


# Projects
### Create Project
As an authorized user, I should be able to create a project.
* In the project creation form, I should be able to set the following attributes:
  * Name (Input Field)
  * Description (Textarea Field)
  * Start Date / End Date (calendar input)
  * Priority (Low, Medium, High) (select dropdown)
  * Status (off track, at risk, on track) (select dropdown)
  * Teammates (team User Stories described in Teams section)
  * Private / Public (boolean check box)
* Acceptance Criteria:
  * There should be a form modal with appropriate fields as described above
  * All fields are required
  * The form should clearly indicate what type of data is required (should be placeholders in the fields describing what to input)
  * If the form is submitted with incorrect input, the form should be rendered with error messages and pre-populated input fields with previous values
  * Submit and Cancel buttons at the bottom of the form
  * Can click outside of the form modal to close the modal
  * If the form is submitted without any errors, the user should be redirected to the project page

### View Project 
As an authorized user, I should be able to view the project details on the project page. 
* The project page should have an overview tab and a tasks tab
   * The overview tab should show the following details:
      * Description
      * Priority
      * Status
      * Progress Bar
      * Teammates
   * The tasks tab should show a table with the following columns:
      * Task Name
      * Assignee
      * Due Date
      * Priority
      * Status
* Acceptance Criteria:
  * The description page should show the pre-populated value of the Project object
  * The Progress Bar should show a percentage as Completed Tasks / Total Tasks
  * Teammates should be displayed with their full name with their occupation
    * There should be an edit option (if i am the project owner) that to add or remove team members as described in the Team User Stories

As an authorized user, I should be able to view all the projects that I am assigned to and the ones I have completed and archived.
* My projects page should have an In Progress tab and Archived tab.
   * The In Progress tab should show the following details:
      * Project Name
      * Description
      * End Date
      * Priority
      * Status
   * The Archived tab should show the same details as the In Progress tab, but only show the archived projects

### Update Project
As an authorized user and project owner, I should be able to edit the project details on the project page. 
* The project page should have a 3 dot menu on the header with options to edit or delete the project
* Acceptance Criteria:
  * Clicking on the edit option from the header brings up the edit project form modal where I can edit every attribute of the project
  * Option to mark as completed (only project owner)
  * Form validations
  * Clicking on the edit teammate option brings up a form to add or remove teammates


### Delete Project
As an authorized user and project owner, I should be able to delete the project on the project page. 
* Acceptance Criteria:
  * To delete the project, we can click on the delete option to delete the project on the project overview page. 
  * Clicking on the delete button should trigger the confirmation modal to confirm if we want to delete the project
  * Deleting the project deletes the team 

# Tasks
### Create Task
As an authorized user I should be able to create a new task on a project, so that I can create a task to be completed  
* In the project page, on the tasks tab, above the table, there is an “add task” button which prompts the task form modal
  * In the project creation form, I should be able to set the following attributes:
    * Name (Input Field)
    * Description (Textarea Field)
    * Assignee (select dropdown of to yourself or team members that belong to this project)
    * Due Date (calendar dropdown)
    * Priority (Low, Medium, High) (select dropdown)
    * Status (off track, at risk, on track) (select dropdown)
* Acceptance Criteria:
  * There should be a form modal with appropriate fields as described above
  * All fields are required
  * The form should clearly indicate what type of data is required (should be placeholders in the fields describing what to input)
  * If the form is submitted with incorrect input, the form should be rendered with error messages and pre-populated input fields with previous values
  * Submit and Cancel buttons at the bottom of the form
  * Can click outside of the form modal to close the modal
  * If the form is submitted without any errors, the user should be redirected to the project page

### View Task
As an authorized user, I should be able to view all tasks on a project and completed tasks of other users.
* There will be a tab titled “Tasks” with two sections
   * In Progress
      * This sections displays a table with task details:
         * Task Name
         * Assignee
         * Due Date
         * Priority
         * Status
      * Edit / Delete icons on each row
   * Completed
      * This section displays a table with task details:
         * Task Name
         * Assignee
         * Due Date
         * Status (Completed only)
* Acceptance Criteria:
  * The table should be clearly spaced and formatted to display all ongoing tasks of that project
  * The in progress table should have 5 columns
  * The completed table should have 4 columns

### Update Task
As an authorized user, I should be able to edit tasks assigned to me, so I can update or change any task information
* Clicking on the edit icon on the task should prompt the edit task form modal to open
   * The form modal should also have an option to “Mark as Completed”
      * Marking as completed changes the isCompleted to be True, removes the task from the In Progress table and moves it to the Completed table
* I should be able to edit the following fields:
  * Task Name
  * Assignee
  * Due Date
  * Priority
  * Status
* Acceptance Criteria:
  * There should be edit buttons on each row of the table
  * Editing the task should re render the table to display updated fields
  * Form modal
     * Update Task and Cancel buttons
     * Clicking out the form will close the modal
     * Appropriate error handling if any should be shown to the user

### Delete Task
As an authorized user, I can delete any tasks assigned to me, so that  I can remove tasks that is not needed
* There will be a delete button on each row for each task
  * Clicking the button should prompt a delete confirmation modal
* Acceptance Criteria:
  * Confirming the delete should successfully delete the task off of the table and the project
  * There should also be a cancel button on the confirmation modal

# Profile Page
### Viewing Profile Page
As an authorized user, I should be able to navigate to my profile page, so that I can see the information associated with my account 
* Acceptance Criteria:
  * I should be able to see the full name of the user, the email address, private/public tasks (if I am the user - private too), description/bio

### Updating Profile Page
As an authorized user, I should be able to edit to my profile page, so that I can update  the information associated with my account 

* Acceptance Criteria:
  * I should be able to edit all attributes of the profile (except tasks and email address)

# About Page
As a Developer I want to display links to my GitHub and LinkedIn profiles so recruiters could easily find my other projects

* Acceptance Criteria:
  * There is a link available for authorized and unauthorized users, that is leading to the page containing all creators' links to GitHub and LinkedIn.
