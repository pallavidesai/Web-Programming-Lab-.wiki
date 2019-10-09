# Web-Mobile Programming Lab1

## Submitted by 

### Name - Pallavi Desai | Id- 11

### Name - Harish Tata | Id- 35

## Demo of student Portal

![](https://www.youtube.com/watch?v=dpG7OG1Ef7Y)

# Student Portal

[https://www.youtube.com/watch?v=dpG7OG1Ef7Y](https://www.youtube.com/watch?v=dpG7OG1Ef7Y)

## Objective

* Creating a Student portal web application which will render below details in different web pages
* Rendering user Account details through Sign-In and Sign-Up
* Rendering single student details such as Name, contact information
* Rendering courses, including all the courses, enrolled
* linking books to UMKC bookstore
* linking Calendar to UMKC Calendar
* Creating three follow students
* Creating individual pages for subcategories
* Using as many widgets as possible

## Technologies used

* Angular
* Node.JS and npm
* MLab
* HTML CSS Bootsrap

## Components 

## Login Component 

### Approach 

* Created login UI using HTML, CSS, and Bootstrap using form elements

![](https://github.com/pallavidesai/Web-Programming-Lab-/blob/master/Docs/clogin1.JPG)

* On click of the login button, credentials are compared with input and credentials from Mlab 
* User will be redirected to Adding the login page

![](https://github.com/pallavidesai/Web-Programming-Lab-/blob/master/Docs/clogin.JPG)

### Output

![](https://github.com/pallavidesai/Web-Programming-Lab-/blob/master/Docs/login1.JPG)

### Validation

![](https://github.com/pallavidesai/Web-Programming-Lab-/blob/master/Docs/login.JPG)

## Register Component

### Approach

* Created Register UI using HTML, CSS, and Bootstrap using form elements

![](https://github.com/pallavidesai/Web-Programming-Lab-/blob/master/Docs/cregister.JPG)

* On click of register button we will post user details to Mlab
* User will be redirected to Adding the courses page

![](https://github.com/pallavidesai/Web-Programming-Lab-/blob/master/Docs/cregister1.JPG)

### Output

![](https://github.com/pallavidesai/Web-Programming-Lab-/blob/master/Docs/register.JPG)

### Validation

* If user mail ID already exits error message is displayed. 
* If any of the fields are left empty user is notified

![](https://github.com/pallavidesai/Web-Programming-Lab-/blob/master/Docs/registerv.JPG)

## Home Page

### Approach

* Home page has a  list of courses and course details
* There is side menu to redirect to courses
* Created web page using HTML, CSS, and bootstrap  

![](https://github.com/pallavidesai/Web-Programming-Lab-/blob/master/Docs/homec1.JPG)

* http get is called to Mlab and courses details of user is fetched 

![](https://github.com/pallavidesai/Web-Programming-Lab-/blob/master/Docs/home1.JPG)
* Using tile of html, data fetched is displayed 

### Output

![](https://github.com/pallavidesai/Web-Programming-Lab-/blob/master/Docs/home.JPG)

## View Profile and Edit Profile

### Approach

* User details that user has entered during registration will be entered in mongo
* When view button is pressed, the user is taken to view the profile page
* User can update details in profile page which will be then updated to MLab when save button is clicked
* Mlab get http function is called and we are able to get user details 

![](https://github.com/pallavidesai/Web-Programming-Lab-/blob/master/Docs/home1.JPG)

### Output

![](https://github.com/pallavidesai/Web-Programming-Lab-/blob/master/Docs/profileb.JPG)

* Mlab data before the profile update

![](https://github.com/pallavidesai/Web-Programming-Lab-/blob/master/Docs/profileb1.JPG)

* I have updated the last name of the user to Tata

![](https://github.com/pallavidesai/Web-Programming-Lab-/blob/master/Docs/profilea.JPG)

* Data in the mLab is changed 

![](https://github.com/pallavidesai/Web-Programming-Lab-/blob/master/Docs/profilea1.JPG)

## Edit Courses

### Approach

* After adding courses the user has the option to edit courses
* Array of courses is maintained for each document of the user
* When course is edited, user course array is updated 

![](https://github.com/pallavidesai/Web-Programming-Lab-/blob/master/Docs/editc.JPG)

### Output

### Document and Page before editing 

![](https://github.com/pallavidesai/Web-Programming-Lab-/blob/master/Docs/edit.JPG)

![](https://github.com/pallavidesai/Web-Programming-Lab-/blob/master/Docs/edit1.JPG)

### Document and Page after editing 

![](https://github.com/pallavidesai/Web-Programming-Lab-/blob/master/Docs/edita.JPG)

![](https://github.com/pallavidesai/Web-Programming-Lab-/blob/master/Docs/edita1.JPG)

## Delete course

### Approach

* Courses once added can be deleted 
* RemoveOne from Mlab will be called and that element from courses array will be removed 

### Output

### Before deleting documents in mongo and page

![](https://github.com/pallavidesai/Web-Programming-Lab-/blob/master/Docs/deleteb1.JPG)

![](https://github.com/pallavidesai/Web-Programming-Lab-/blob/master/Docs/delete.JPG)

### After deleting documents in mongo and page

![](https://github.com/pallavidesai/Web-Programming-Lab-/blob/master/Docs/deletea.JPG)

![](https://github.com/pallavidesai/Web-Programming-Lab-/blob/master/Docs/deletea1.JPG)

## Calendar

* When the user clicks on the calendar menu, we are redirected to UMKC calendar

![](https://github.com/pallavidesai/Web-Programming-Lab-/blob/master/Docs/calendar.JPG)

## Bookstore

* When the user clicks on the bookstore menu, we are redirected to UMKC bookstore

![](https://github.com/pallavidesai/Web-Programming-Lab-/blob/master/Docs/books.JPG)

## Conclusion 

* We used angular as our front end 
* Mlab as the backend database
* We used node.JS for backend development 
* Using all these technologies we developed student portal 
* This has been good understanding for design 

## References

* [https://angular.io/guide/pipes](https://angular.io/guide/pipes)
* [https://www.w3schools.com/bootstrap/bootstrap_templates.asp](https://www.w3schools.com/bootstrap/bootstrap_templates.asp)
* [https://stackoverflow.com/questions/49630515/getting-back-updated-object-mlab-api-put](https://stackoverflow.com/questions/49630515/getting-back-updated-object-mlab-api-put)
* [https://docs.mlab.com/connecting/](https://docs.mlab.com/connecting/)
* [https://www.mongodb.com/blog/post/building-your-first-application-mongodb-creating-rest-api-using-mean-stack-part-1](https://www.mongodb.com/blog/post/building-your-first-application-mongodb-creating-rest-api-using-mean-stack-part-1)

