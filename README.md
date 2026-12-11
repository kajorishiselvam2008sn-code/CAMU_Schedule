# Ex08 CAMU Schedule using Bootstrap
## Date:

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :

<!DOCTYPE html>
<html>
<head>
    <title>CAMU Schedule</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body class="bg-light">

    <div class="container mt-4">

        <div class="bg-primary text-white text-center p-4 rounded">
            <h1>CAMU SCHEDULE</h1>
            <p>Weekly Class Timetable</p>
        </div>

        <h3 class="text-center mt-4">My Class Schedule</h3>

        <div class="table-responsive mt-3">
            <table class="table table-bordered table-striped table-hover text-center">

                <thead class="table-dark">
                    <tr>
                        <th>Day</th>
                        <th>9-10 AM</th>
                        <th>10-11 AM</th>
                        <th>11-12 PM</th>
                        <th>12-1 PM</th>
                        <th>1-2 PM</th>
                        <th>2-3 PM</th>
                    </tr>
                </thead>

                <tbody>
                    <tr>
                        <td>Monday</td>
                        <td>Maths</td>
                        <td>Python</td>
                        <td>Physics</td>
                        <td>Lunch</td>
                        <td>English</td>
                        <td>Web</td>
                    </tr>

                    <tr>
                        <td>Tuesday</td>
                        <td>Python</td>
                        <td>Maths</td>
                        <td>English</td>
                        <td>Lunch</td>
                        <td>Physics</td>
                        <td>Lab</td>
                    </tr>

                    <tr>
                        <td>Wednesday</td>
                        <td>Physics</td>
                        <td>Web</td>
                        <td>Maths</td>
                        <td>Lunch</td>
                        <td>Python</td>
                        <td>English</td>
                    </tr>

                    <tr>
                        <td>Thursday</td>
                        <td>English</td>
                        <td>Physics</td>
                        <td>Python</td>
                        <td>Lunch</td>
                        <td>Maths</td>
                        <td>Lab</td>
                    </tr>

                    <tr>
                        <td>Friday</td>
                        <td>Web</td>
                        <td>Maths</td>
                        <td>English</td>
                        <td>Lunch</td>
                        <td>Python</td>
                        <td>Physics</td>
                    </tr>
                </tbody>

            </table>
        </div>
    </div>

    <footer class="bg-dark text-white text-center p-3 mt-4">
        © 2026 CAMU Schedule. All Rights Reserved.
    </footer>

</body>
</html>


## OUTPUT:

<img width="1702" height="603" alt="Screenshot 2026-12-12 002822" src="https://github.com/user-attachments/assets/690668cd-873d-459c-b10f-6a6b5cee9129" />

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
