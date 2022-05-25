## 1. New account creation, login, and guest/demo login
* Users can sign-up, login, and log out
* Demo Login
* Users can't use _any_ features without signing up and logging in
* Logged in users are directed to the home page
* Logged out users are directed to the splash page

## 2. Projects
* Users can browse all projects they’ve created and are a member of
* Users can (CREATE), view (READ), (EDIT), and (DELETE) a project 
  * Projects have the following attributes: 
      * Name, Description, Timeline, Priority (low, medium high), Status (incomplete, in progress, complete), Team Assignment (select dropdown menu of teams current user is a member of), Public/Private
* Projects progress (% completion) show on project overview and home page.
* Users can mark a project as "completed", which then gets classified as “archived”

## 3. Tasks
* Users can (CREATE), view (READ), (EDIT), and (DELETE) a task to their project
  * Tasks have the following attributes: 
    * Name, Team Member Assignee, Priority (low, medium high), Status(incomplete, in progress, complete), Due Date, Content (description)

## 4. Teams 
* Users can (CREATE) and view (READ) teams/team members of their own project or any public project
* User that created the Team (team owner) can (EDIT) and (DELETE) team members by username or email address
* Teams are created through the project creation. Users can add as many team members as they wish through username or email address
* Users can view teams by navigating to the project overview and viewing the team members assigned to the project

## 5. Profile for each user
* Profile is auto-generated upon sign-up
* Profiles contain the following attributes: 
  * public/private tasks of that user
  * name, username, description/bio 
* Users may (EDIT) their profile
* Team members can see user’s public tasks on that profile

## 6. Production README

## 7. Hosting on Heroku

## Bonus: 

### Calendar
* Users can view the tasks they are assigned
* Task bar lengths are shown on calendar from max(today, assigned date) to the due date
* Task bars show the name of the task
* clicking the task bar should open the task modal where you can edit the task

### Comments on tasks
* Users can post comments on a task
* Users can edit/delete their own comments
* Users can view comments on tasks 
