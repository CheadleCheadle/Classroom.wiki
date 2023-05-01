# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the signup page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the login page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass.

### Demo User

* As an unregistered and unauthorized user, I would like to find a clear button for opening the login page to allow me to signup or login.
  * When I'm on the login page:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying the signup / login options.
      * So that I can easily log out to keep my information secure.

## Classes

### Create Classes
* As a logged in user, I want to be able to create new Classes.
 * When I'm on the `/classes` page and have the Create Class Modal open:
   * I can enter the class name, section, subject and room.
    
### Viewing Classes

* As a logged in user who is either the teacher or a student of the class, I want to view the class's details.'
  * So that I can view the list of upcoming assignments.
  * As a logged in user, I want to view a page at `/classes` that will display all the classes I host and am a student of
    * So that I can easily navigate to a certain class.

### Updating Classes

* As a logged in user who is the teacher of the class, I want to be able to update the class's name, section, subject, and room name.

### Deleting Classes

* As a logged in user who is the teacher of the class, I want to be able to delete the class I teach.

## Assignments

### Creating Assignments

* As a logged in user who is the teacher of the class, I want to be able to create new assignments.
  * When I'm on the `/class/:classId/assignments/new` page:
  * I can create a new assignment with a title, instructions, total points, due-date and topic.
    * So that I can create new assignments for students.

### Viewing Assignments

* As a logged in user who is the teacher of the class or a student, I want to be able to view all the assignments.
  * When I'm on the `/class/:classId/classwork` page:
    * I can view a list of assignments.
* As a logged in user who is the teacher of the class, I want to be able to view the details of an assignment.
  * When I'm on the `/class/:classId/assignment/:assignmentId/teacher` page:
    * I can view how many students have submitted the assignment, and how many haven't.

* As a logged in user who is a student of a class, I want to be able to view the details of an assignment.
  * When I'm on the `/class/:classId/assignments/:assignmentId` page:
    * I can view the assignments description, name, total points, comments, and attach a pdf of my work.

### Updating Assignments
* As a logged in user who is the teacher of the class, I want to be able to edit an assignment.
  * When I'm on the `/class/:classId/assignments/:assignmentId` page:
    * I can edit the title, description, total-points, due date, and topic of the assignment.

### Deleting Assignments
* As a logged in user who is the teacher of the class, I want to be able to delete an assignment.
  * When I'm on the /class/:classId/classwork` page:
    * I can click on an assignments options gear handle and open a portal that allows for deletion.

## Creating Announcements
* As a logged in user who is the teacher of the class, I want to be able to create announcements.
  * When I'm on the `/class/:classId/` page:
    * I can click on create a new announcement.
    * So that I can create a new announcement.

## Grading Assignment Submissions
* As a logged in user who is the teacher of the class, I want to be able to grade assignments for all students of the class.
  * When I'm on the `class/:classId/grades` page:
    * I can grade all assignment submissions for each assignment and student
    * I can view and download the specific submission for each user's assignment.

## Joining Classes
* As a logged in user, I want to be able to join classes by using a 6 digit code that is displayed in the details of each class.
  * When I'm on the `class/:classId` page and I am a teacher:
    * I can view the class code.
    * The class code is visible only to the teacher of the class.
    * As a user who isn't already apart of the class, if I am given the class code by my teacher.
    * I can use that code to join the class on the `/classes/join` page.
    * If I am already apart of the class and I try to join.
    * I will get a message saying I'm already apart of that class.
    * If I use an invalid code.
    * I will get a message saying that the code is invalid.

## About me
* On the landing page, I want to be able to navigate to my github and linkedin profiles.
  * On the landing page, in the bottom left corner is a question mark icon that when clicked
  * will display two icons.
  * One for github and one for linkedin.


