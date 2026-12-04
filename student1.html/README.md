<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Student Information Portal</title>

    <style>
        /* General CSS */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            background: #f1f5f9;
            color: #333;
        }

        /* Header */
        header {
            background: linear-gradient(135deg, #1e3a8a, #2563eb);
            color: white;
            padding: 25px;
            text-align: center;
        }

        header h1 {
            font-size: 30px;
        }

        header p {
            margin-top: 8px;
        }

        /* Navigation */
        nav {
            background: #172554;
            padding: 15px;
            text-align: center;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 15px;
            font-weight: bold;
            transition: 0.3s;
        }

        nav a:hover {
            color: #facc15;
        }

        /* Main Container */
        .container {
            width: 90%;
            max-width: 1100px;
            margin: 30px auto;
        }

        /* Welcome Section */
        .welcome {
            background: white;
            padding: 25px;
            border-radius: 12px;
            box-shadow: 0 3px 10px #00000015;
            margin-bottom: 25px;
        }

        .welcome h2 {
            color: #1e40af;
            margin-bottom: 10px;
        }

        /* Dashboard Cards */
        .dashboard {
            display: grid;
            grid-template-columns: repeat(
                auto-fit, minmax(200px, 1fr)
            );
            gap: 20px;
            margin-bottom: 30px;
        }

        .card {
            background: white;
            padding: 25px;
            border-radius: 12px;
            text-align: center;
            box-shadow: 0 3px 10px #00000015;
            transition: 0.3s;
            border-top: 5px solid #2563eb;
        }

        .card:hover {
            transform: translateY(-7px);
            box-shadow: 0 8px 20px #00000025;
        }

        .card h3 {
            color: #64748b;
            margin-bottom: 12px;
        }

        .card p {
            font-size: 25px;
            font-weight: bold;
            color: #1e40af;
        }

        /* Sections */
        .section {
            background: white;
            padding: 25px;
            margin-bottom: 25px;
            border-radius: 12px;
            box-shadow: 0 3px 10px #00000015;
        }

        .section h2 {
            color: #1e40af;
            margin-bottom: 20px;
            border-bottom: 2px solid #dbeafe;
            padding-bottom: 10px;
        }

        /* Student Profile */
        .profile {
            display: flex;
            gap: 25px;
            align-items: center;
            flex-wrap: wrap;
        }

        .profile img {
            width: 120px;
            height: 120px;
            border-radius: 50%;
            object-fit: cover;
            border: 4px solid #2563eb;
        }

        .profile-details p {
            margin: 10px 0;
        }

        /* Table */
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 15px;
        }

        th, td {
            padding: 14px;
            text-align: center;
            border-bottom: 1px solid #ddd;
        }

        th {
            background: #2563eb;
            color: white;
        }

        tr:hover {
            background: #eff6ff;
        }

        /* Buttons */
        .btn {
            background: #2563eb;
            color: white;
            padding: 10px 20px;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            transition: 0.3s;
        }

        .btn:hover {
            background: #1e3a8a;
        }

        /* Footer */
        footer {
            background: #172554;
            color: white;
            text-align: center;
            padding: 20px;
            margin-top: 30px;
        }

        /* Responsive Design */
        @media(max-width: 600px) {
            header h1 {
                font-size: 23px;
            }

            nav a {
                display: inline-block;
                margin: 8px;
            }

            .profile {
                flex-direction: column;
                text-align: center;
            }

            table {
                font-size: 12px;
            }

            th, td {
                padding: 8px;
            }
        }
    </style>
</head>

<body>

    <!-- Header -->
    <header>
        <h1>Student Information Portal</h1>
        <p>Welcome to Our College Student Dashboard</p>
    </header>

    <!-- Navigation -->
    <nav>
        <a href="#home">Home</a>
        <a href="#profile">Profile</a>
        <a href="#attendance">Attendance</a>
        <a href="#results">Results</a>
        <a href="#contact">Contact</a>
    </nav>

    <div class="container">

        <!-- Welcome -->
        <section class="welcome" id="home">
            <h2>Welcome, Rahul!</h2>
            <p>
                Welcome to your student portal.
                View your academic details, attendance,
                examination results and other information here.
            </p>
        </section>

        <!-- Dashboard -->
        <div class="dashboard">

            <div class="card">
                <h3>Student ID</h3>
                <p>STU1025</p>
            </div>

            <div class="card">
                <h3>Attendance</h3>
                <p>92%</p>
            </div>

            <div class="card">
                <h3>CGPA</h3>
                <p>8.7</p>
            </div>

            <div class="card">
                <h3>Semester</h3>
                <p>IV</p>
            </div>

        </div>

        <!-- Profile -->
        <section class="section" id="profile">
            <h2>Student Profile</h2>

            <div class="profile">

                <img
                    src="https://via.placeholder.com/120"
                    alt="Student Photo"
                >

                <div class="profile-details">
                    <p><b>Name:</b> Rahul Kumar</p>
                    <p><b>Roll Number:</b> 1025</p>
                    <p><b>Department:</b> Computer Science</p>
                    <p><b>Email:</b> rahul@example.com</p>
                    <p><b>Phone:</b> 9876543210</p>
                    <p><b>Year:</b> Second Year</p>
                </div>

            </div>
        </section>

        <!-- Attendance -->
        <section class="section" id="attendance">
            <h2>Attendance Details</h2>

            <table>
                <tr>
                    <th>Subject</th>
                    <th>Total Classes</th>
                    <th>Attended</th>
                    <th>Percentage</th>
                </tr>

                <tr>
                    <td>HTML & CSS</td>
                    <td>40</td>
                    <td>38</td>
                    <td>95%</td>
                </tr>

                <tr>
                    <td>Java</td>
                    <td>40</td>
                    <td>36</td>
                    <td>90%</td>
                </tr>

                <tr>
                    <td>Python</td>
                    <td>40</td>
                    <td>37</td>
                    <td>92.5%</td>
                </tr>

                <tr>
                    <td>Database</td>
                    <td>40</td>
                    <td>35</td>
                    <td>87.5%</td>
                </tr>
            </table>
        </section>

        <!-- Results -->
        <section class="section" id="results">
            <h2>Examination Results</h2>

            <table>
                <tr>
                    <th>Subject</th>
                    <th>Marks</th>
                    <th>Grade</th>
                    <th>Status</th>
                </tr>

                <tr>
                    <td>HTML & CSS</td>
                    <td>92</td>
                    <td>A+</td>
                    <td>Pass</td>
                </tr>

                <tr>
                    <td>Java</td>
                    <td>85</td>
                    <td>A</td>
                    <td>Pass</td>
                </tr>

                <tr>
                    <td>Python</td>
                    <td>88</td>
                    <td>A</td>
                    <td>Pass</td>
                </tr>

                <tr>
                    <td>Database</td>
                    <td>90</td>
                    <td>A+</td>
                    <td>Pass</td>
                </tr>
            </table>

        </section>

        <!-- Contact -->
        <section class="section" id="contact">
            <h2>Contact Information</h2>

            <p><b>College:</b> ABC Engineering College</p>
            <p><b>Email:</b> info@abccollege.edu</p>
            <p><b>Phone:</b> 9876543210</p>
            <br>

            <button class="btn" onclick="alert('Thank you for visiting!')">
                Contact Us
            </button>
        </section>

    </div>

    <!-- Footer -->
    <footer>
        <p>&copy; 2026 Student Information Portal</p>
        <p>Designed using HTML and CSS</p>
    </footer>

</body>
</html>

