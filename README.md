# Ex03 Time Table
## Date:02-12-2026
## Reference no: 26002545 

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
time.html 
```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Semester Examination Timetable - December 2026</title>
</head>
<body>

<p align="center">
  <img src="/static/logo.png" alt="Saveetha Engineering College - Autonomous - Affiliated to Anna University - TNEA Code 1216" width="100%">
</p>

<h1 align="center">Semester Examination Timetable</h1>
<p align="center">B.E. Computer Science and Engineering | First Year | December 2026</p>

<table border="1" cellpadding="10" cellspacing="0" width="100%">
  <thead>
    <tr bgcolor="#cfe8dc">
      <th align="left">Date</th>
      <th align="left">Day</th>
      <th align="left">Subject Code</th>
      <th align="left">Subject</th>
      <th align="left">Session</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>04 Dec 2026</b></td>
      <td>Friday</td>
      <td>19SH221</td>
      <td>Calculus and Matrix Algebra</td>
      <td>9:30 AM - 12:30 PM</td>
    </tr>
    <tr>
      <td><b>10 Dec 2026</b></td>
      <td>Thursday</td>
      <td>19SH131</td>
      <td>Python Programming</td>
      <td>9:30 AM - 12:30 PM</td>
    </tr>
    <tr>
      <td><b>16 Dec 2026</b></td>
      <td>Wednesday</td>
      <td>19SH211</td>
      <td>Statistics and Numerical Methods</td>
      <td>9:30 AM - 12:30 PM</td>
    </tr>
    <tr>
      <td><b>22 Dec 2026</b></td>
      <td>Tuesday</td>
      <td>19AI4141</td>
      <td>Fundamentals of Web Application and Development</td>
      <td>9:30 AM - 12:30 PM</td>
    </tr>
    <tr>
      <td><b>29 Dec 2026</b></td>
      <td>Tuesday</td>
      <td>19CSE301</td>
      <td>Communicative English</td>
      <td>9:30 AM - 12:30 PM</td>
    </tr>
  </tbody>
</table>

<h2>December 2026 Calendar</h2>
<p>Exam days are shown in bold with the subject code. Sundays and 25 December are holidays.</p>

<table border="1" cellpadding="8" cellspacing="0" width="100%">
  <thead>
    <tr bgcolor="#cfe8dc">
      <th>Sun</th><th>Mon</th><th>Tue</th><th>Wed</th><th>Thu</th><th>Fri</th><th>Sat</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td bgcolor="#f6dcd4">&nbsp;</td><td>&nbsp;</td><td>1</td><td>2</td><td>3</td>
      <td bgcolor="#e3f2ea"><b>4</b><br>19SH221</td><td>5</td>
    </tr>
    <tr>
      <td bgcolor="#f6dcd4">6</td><td>7</td><td>8</td><td>9</td>
      <td bgcolor="#e3f2ea"><b>10</b><br>19SH131</td><td>11</td><td>12</td>
    </tr>
    <tr>
      <td bgcolor="#f6dcd4">13</td><td>14</td><td>15</td>
      <td bgcolor="#e3f2ea"><b>16</b><br>19SH211</td><td>17</td><td>18</td><td>19</td>
    </tr>
    <tr>
      <td bgcolor="#f6dcd4">20</td><td>21</td>
      <td bgcolor="#e3f2ea"><b>22</b><br>19AI4141</td><td>23</td><td>24</td>
      <td bgcolor="#f6dcd4">25<br>Holiday</td><td>26</td>
    </tr>
    <tr>
      <td bgcolor="#f6dcd4">27</td><td>28</td>
      <td bgcolor="#e3f2ea"><b>29</b><br>19CSE301</td><td>30</td><td>31</td>
      <td>&nbsp;</td><td>&nbsp;</td>
    </tr>
  </tbody>
</table>

<h2>Instructions</h2>
<ul>
  <li>Report to the examination hall 20 minutes before the session starts.</li>
  <li>Carry your college ID card and hall ticket to every exam.</li>
</ul>

</body>
</html>
```
## OUTPUT
<img width="1280" height="583" alt="WhatsApp Image 2026-12-02 at 10 45 17 PM" src="https://github.com/user-attachments/assets/b059e034-7169-4cae-95d1-a49bdf7d1ea2" />

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
