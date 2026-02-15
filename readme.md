# my First Repo 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Munzer's HTML Page</title>
    <style>
        /* i watched the lectures and tried to use what we learned */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: Arial, Helvetica, sans-serif;
            background-color: #e9e9e9;
        }
        
        header {
            background-color: #1f4a5c;
            color: white;
            padding: 20px;
            text-align: center;
        }
        
        /* this is for the nav like we saw in lecture 2 */
        nav {
            background-color: #0f2c36;
            padding: 8px;
            margin-top: 10px;
            color: lightgray;
        }
        
        /* flexbox container - from lecture 3 */
        .row {
            display: flex;
            flex-wrap: wrap;
        }
        
        /* left side - form goes here */
        .left-side {
            background-color: #d4e0e8;
            padding: 20px;
            flex: 1 1 280px;
        }
        
        /* right side - table goes here */
        .right-side {
            background-color: white;
            padding: 25px;
            flex: 3 1 500px;
        }
        
        h2 {
            color: #1f4a5c;
            margin-bottom: 15px;
            border-bottom: 2px solid lightgray;
            padding-bottom: 5px;
        }
        
        /* form stuff */
        .input-group {
            margin-bottom: 18px;
        }
        
        label {
            display: block;
            margin-bottom: 4px;
            color: #0f2c36;
            font-weight: bold;
        }
        
        input {
            width: 100%;
            padding: 8px;
            border: 1px solid gray;
            border-radius: 4px;
            font-size: 15px;
        }
        
        button {
            background-color: #1f4a5c;
            color: white;
            border: none;
            padding: 10px 25px;
            border-radius: 4px;
            font-size: 16px;
            margin-top: 5px;
        }
        
        button:hover {
            background-color: #0f2c36;
        }
        
        /* table styling */
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
            border: 1px solid #ccc;
        }
        
        th {
            background-color: #1f4a5c;
            color: white;
            padding: 10px;
            border: 1px solid #0f2c36;
        }
        
        td {
            padding: 8px;
            border: 1px solid #ccc;
        }
        
        /* makes alternating rows different color - i think this looks cool */
        tr:nth-child(even) {
            background-color: #f2f2f2;
        }
        
        footer {
            background-color: #2c3e50;
            color: white;
            text-align: center;
            padding: 15px;
            margin-top: 20px;
            font-size: 14px;
        }
        
        /* for small screens */
        @media (max-width: 700px) {
            .row {
                flex-direction: column;
            }
        }
    </style>
</head>
<body>

    <header>
        <h1>Munzer Elnaw</h1>
        <p>CSC235 - Assignment 2</p>
        <nav>
            <p>home | about | contact</p>
        </nav>
    </header>

    <!-- flexbox row with left and right columns -->
    <div class="row">
        <!-- left side - form (aside) -->
        <div class="left-side">
            <h2>Contact Form</h2>
            <p>this form is on the left side</p>
            
            <form>
                <div class="input-group">
                    <label for="fname">First Name:</label>
                    <input type="text" id="fname" name="fname" placeholder="type first name here">
                </div>
                
                <div class="input-group">
                    <label for="lname">Last Name:</label>
                    <input type="text" id="lname" name="lname" placeholder="type last name here">
                </div>
                
                <div class="input-group">
                    <label for="email">Email:</label>
                    <input type="email" id="email" name="email" placeholder="example@email.com">
                </div>
                
                <button type="submit">Submit</button>
            </form>
            
            <p style="margin-top: 30px;">i used text inputs and email input like lecture 2 showed</p>
        </div>
        
        <!-- right side - main content with table -->
        <div class="right-side">
            <h2>HTML Tags Table</h2>
            <p>this table shows tags from lecture 1 and 2</p>
            
            <table>
                <tr>
                    <th>Tag Name</th>
                    <th>What it does</th>
                </tr>
                <tr>
                    <td>&lt;header&gt;</td>
                    <td>top part of page</td>
                </tr>
                <tr>
                    <td>&lt;nav&gt;</td>
                    <td>navigation links</td>
                </tr>
                <tr>
                    <td>&lt;main&gt;</td>
                    <td>main content area</td>
                </tr>
                <tr>
                    <td>&lt;section&gt;</td>
                    <td>groups content together</td>
                </tr>
                <tr>
                    <td>&lt;aside&gt;</td>
                    <td>sidebar stuff</td>
                </tr>
                <tr>
                    <td>&lt;footer&gt;</td>
                    <td>bottom of page</td>
                </tr>
                <tr>
                    <td>&lt;form&gt;</td>
                    <td>gets user input</td>
                </tr>
                <tr>
                    <td>&lt;table&gt;</td>
                    <td>displays data in rows/columns</td>
                </tr>
            </table>
            
            <h2 style="margin-top: 30px;">Things i learned</h2>
            <ul style="margin-left: 25px;">
                <li>DOM is like a tree of objects</li>
                <li>semantic tags have meaning</li>
                <li>forms need labels and inputs</li>
                <li>tables have tr th and td</li>
                <li>flexbox helps with layout</li>
                <li>media queries make it responsive</li>
            </ul>
        </div>
    </div>

    <footer>
        <p>2026 CSC235 Assignment</p>
    </footer>

</body>
</html>