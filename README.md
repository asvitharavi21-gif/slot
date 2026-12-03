# Ex02 Time Table
## Date: 03/12/2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
~~~
<!DOCTYPE html>
<html>
<head>
    <title>Slot Timetable</title>
</head>
<body>
    <center>
        <img src="logo.png" height="100" width="540">
    </center>
    <br>
    <table align="center" width="540" cellspacing="2" cellpadding="4" border="5" bgcolor="cyan">
        <caption><b>SLOT TIME TABLE - ASVITHA R (26009908)</b></caption>
        <tr align="center">
            <th bgcolor="yellow">Day/Time</th>
            <th bgcolor="yellow">Monday</th>
            <th bgcolor="yellow">Tuesday</th>
            <th bgcolor="yellow">Wednesday</th>
            <th bgcolor="yellow">Thursday</th>
            <th bgcolor="yellow">Friday</th>
            <th bgcolor="yellow">Saturday</th>
        </tr>
        <tr align="center">
            <th bgcolor="yellow">8-10</th>
            <td>ENGINEERING DESIGN AND MODELLING</td>
            <td>FREE SLOT</td>
            <td>ENGINEERING DESIGN AND MODELLING</td>
            <td>FREE SLOT</td>
            <td>PYTHON PROGRAMMING</td>
            <td>CALCULUS AND MATRIX ALGEBRA</td>
        </tr>
        <tr align="center">
            <th bgcolor="yellow">10-12</th>
            <td>PYTHON PROGRAMMING</td>
            <td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
            <td>FREE SLOT</td>
            <td>PUBLIC SPEAKING</td>
            <td>FREE SLOT</td>
            <td>CAREER DEVELOPMENT SKILLS</td>
        </tr>
        <tr align="center">
            <th bgcolor="yellow">12-1</th>
            <td colspan="6">L U N C H</td>
        </tr>
        <tr align="center">
            <th bgcolor="yellow">1-3</th>
            <td>FREE SLOT</td>
            <td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
            <td>FREE SLOT</td>
            <td>CALCULUS AND MATRIX ALGEBRA</td>
            <td>FREE SLOT</td>
            <td>PUBLIC SPEAKING</td>
        </tr>
        <tr align="center">
            <th bgcolor="yellow">3-5</th>
            <td>DIGITAL ELECTRONICS</td>
            <td>PYTHON PROGRAMMING</td>
            <td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
            <td>FREE SLOT</td>
            <td>DIGITAL ELECTRONICS</td>
            <td>FREE SLOT</td>
        </tr>
    </table>
    <br>
    <table align="center" cellspacing="2" cellpadding="4" border="2">
        <tr align="center">
            <th>S. No.</th>
            <th>Subject Code</th>
            <th>Subject Name</th>
        </tr>
        <tr>
            <td align="center">1.</td>
            <td align="center">19AI301</td>
            <td>Python Programming</td>
        </tr>
        <tr>
            <td align="center">2.</td>
            <td align="center">19AI302</td>
            <td>Engineering Design and Modelling</td>
        </tr>
        <tr>
            <td align="center">3.</td>
            <td align="center">19AI414</td>
            <td>Fundamentals of Web Application Development (FWAD)</td>
        </tr>
        <tr>
            <td align="center">4.</td>
            <td align="center">19EE404</td>
            <td>Digital Electronics</td>
        </tr>
        <tr>
            <td align="center">5.</td>
            <td align="center">19EN105</td>
            <td>Public Speaking</td>
        </tr>
        <tr>
            <td align="center">6.</td>
            <td align="center">19EY708</td>
            <td>Career Development Skills</td>
        </tr>
        <tr>
            <td align="center">7.</td>
            <td align="center">19MA201</td>
            <td>Calculus and Matrix Algebra</td>
        </tr>
    </table>
</body>
</html>
~~~

## OUTPUT
![alt text](<Screenshot 2026-12-03 124924.png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
