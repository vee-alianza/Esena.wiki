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
      * Name, Description, Timeline, Priority (low, medium high), Team Assignment (select dropdown menu of teams current user is a member of), Public/Private
* Projects progress (% completion) show on project overview and home page.
* Users can mark a project as "completed", which then gets classified as “archived”

## 3. Tasks
* Users can (CREATE), view (READ), (EDIT), and (DELETE) a task to their project
  * Tasks have the following attributes: 
    * Name, Team Member Assignee, Priority (low, medium high), Status(incomplete, in progress, complete), Due Date, Content (description)

## 4. Teams 
* logged in users can create a team
* logged in users can view teams/team members
* team owner can edit/delete team members by username
* teams are created through the teams feature, can add as many team members as you’d like through username
* teams have name, team members
* can view teams through teams feature on sidebar
* can edit/delete team

## 5. Profile for each user
* profiles contain public/private tasks of that user
* a user may edit their name, username, description/bio 
* team members can see user’s public tasks on that profile

## 6. Production README

## 7. Hosting on Heroku

## Bonus: 

### Calendar
* logged in users can view the tasks they are assigned
* task bar lengths are shown on calendar from max(today, assigned date) to the due date
* task bars show the name of the task
* clicking the task bar should open the task modal where you can edit the task

### Comments on tasks
* logged in users can post comments on a task
* logged in users can edit/delete their own comments
* all users can view comments on tasks 
