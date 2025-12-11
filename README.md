<!DOCTYPE html>
<html>
<head>
    <title>Vision Institute</title>
    <style>
        body {
            margin: 0;
            font-family: Arial;
            background: #f2f4f7;
        }
        header {
            background: #0b63d6;
            color: white;
            padding: 15px;
            text-align: center;
            font-size: 24px;
            font-weight: bold;
        }
        nav {
            background: white;
            padding: 10px;
            text-align: center;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
        }
        nav a {
            margin: 10px;
            text-decoration: none;
            color: #0b63d6;
            font-weight: bold;
        }
        .hero {
            padding: 40px;
            text-align: center;
        }
        iframe {
            width: 90%;
            max-width: 500px;
            height: 250px;
            border-radius: 10px;
        }
        .card-container {
            display: flex;
            justify-content: center;
            gap: 15px;
            flex-wrap: wrap;
            padding: 20px;
        }
        .card {
            background: white;
            padding: 15px;
            border-radius: 10px;
            width: 200px;
            text-align: center;
            box-shadow: 0 2px 6px rgba(0,0,0,0.1);
        }
        .section {
            width: 90%;
            max-width: 700px;
            background: white;
            margin: 20px auto;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 2px 6px rgba(0,0,0,0.1);
        }
        input, textarea {
            width: 100%;
            padding: 8px;
            margin-top: 8![screenshot 8](https://github.com/user-attachments/assets/47734996-da68-4d37-a88b-02c11cf57d26)
![screenshot 7](https://github.com/user-attachments/assets/9d584e2d-905c-4b0c-9a5e-1d7471d3d059)
![screenshot 6](https://github.com/user-attachments/assets/560803f2-cf45-4eb3-b26f-f45a0a0f0aba)
![screenshot 5](https://github.com/user-attachments/assets/01c0e6cc-8a32-4d01-b885-3486bcc9c0ef)
![screenshot 4](https://github.com/user-attachments/assets/6e4c43c5-8d1d-43b1-8b97-18ffd786c202)
![screenshot 3](https://github.com/user-attachments/assets/da7fa379-b086-47b1-a75d-bd61a9835d2c)
![screenshot 2](https://github.com/user-attachments/assets/3d26eae3-19f6-4884-9661-4ce21ed96e25)
![screenshot 1](https://github.com/user-attachments/assets/c4c03b26-c6ae-4dfc-b433-750afba9fffd)
px;
            border: 1px solid #ddd;
            border-radius: 6px;
        }
        button {
            padding: 8px 14px;
            background: #0b63d6;
            color: white;
            border: none;
            border-radius: 6px;
            cursor: pointer;
        }
        footer {
            background: #0b63d6;
            color: white;
            text-align: center;
            padding: 10px;
            margin-top: 20px;
        }

        /* LOGIN PAGE STYLE */
        #loginBox {
            width: 320px;
            margin: 60px auto;
            padding: 25px;
            background: white;
            border-radius: 10px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.2);
            text-align: center;
        }
    </style>
</head>

<body>

<header>Vision Institute</header>

<nav>
    <a href="#" onclick="showLogin()">Login</a>
    <a href="#" onclick="showWebsite()">Home</a>
    <a href="#about">About Us</a>
    <a href="#video">Video</a>
    <a href="#feedback">Feedback</a>
    <a href="#contact">Contact</a>
</nav>

<!-- LOGIN PAGE -->
<div id="loginPage">
    <div id="loginBox">
        <h2>Login</h2>
        <input type="text" id="username" placeholder="Enter Username">
        <input type="password" id="password" placeholder="Enter Password">
        <button onclick="login()">Login</button>
    </div>
</div>

<!-- MAIN WEBSITE CONTENT -->
<div id="mainContent" style="display:none;">

<div class="hero">
    <h2>Welcome to Vision Institute</h2>
    <p>Your trusted online learning platform!</p>
</div>

<!-- Video Section -->
<div id="video" class="section" style="text-align:center;">
    <h2>Demo Video</h2>
     <iframe src="https://www.youtube.com/embed/20W7BML1JRI" allowfullscreen></iframe>
    <h2>HTML FULL COURSE </h2>
    <iframe src="https://www.youtube.com/embed/DbRXv5TXMEE" allowfullscreen></iframe>
    <h2>CSS FULL COURSE </h2>
    <iframe src="https://www.youtube.com/embed/1Rs2ND1ryYc" allowfullscreen></iframe>
</div>

<!-- Courses -->
<h2 style="text-align:center;">Our Courses</h2>
<div class="card-container">
    <div class="card"><h4>Physics</h4><p>Basic to Advanced</p></div>
    <div class="card"><h4>Chemistry</h4><p>Complete Course</p></div>
    <div class="card"><h4>Maths</h4><p>Beginner Friendly</p></div>
</div>

<!-- Physics Video -->
<div class="section">
    <h1>Physics Full Course</h1>
    <h2>COMPLETE PHYSICS CLASS 11th</h2>
    <iframe src="https://www.youtube.com/embed/FSlOdXN7leo" allowfullscreen></iframe>

    <h2>ROTATIONAL MOTION</h2>
    <iframe src="https://www.youtube.com/embed/p06331ToyhY" allowfullscreen></iframe>

    <h2>GRAVITATION</h2>
    <iframe src="https://www.youtube.com/embed/Rgsg4NgwrXI" allowfullscreen></iframe>
</div>

<!--Maths videos-->
<div class="section">
    <h1>Maths Full Course</h1>
    <h2>KTG AND THERMODYNAMICS</h2>
    <iframe src="https://www.youtube.com/embed/JAvi2K_DbbI" allowfullscreen></iframe>

    <h2>MATRIX</h2>
    <iframe src="https://www.youtube.com/embed/7sQygqcJIY0" allowfullscreen></iframe>
</div>

<!-- Feedback Form -->
<div id="feedback" class="section">
    <h2>Feedback Form</h2>
    <label>Your Name</label>
    <input type="text" id="name">
    <label>Your Feedback</label>
    <textarea id="feedbackMsg" rows="4"></textarea>

    <button onclick="submitFeedback()">Submit</button>
    <p id="thanks" style="color:green;margin-top:10px;"></p>
</div>

<!-- Contact Section -->
<div id="contact" class="section">
    <h2>Contact Us</h2>
    <p><strong>Phone:</strong> +91 9876543210</p>
    <p><strong>Email:</strong> visioninstitute@gmail.com</p>
</div>

<!-- About Us -->
<div id="about" class="section">
    <h2>About Us</h2>
    <p>
        Vision Institute is a simple and effective online learning platform 
        designed for students. Our goal is to provide affordable classes, 
        easy-to-understand explanations, and quality study materials.
    </p>
</div>

<footer>
    © 2025 Vision Institute. All Rights Reserved.
</footer>

</div> <!-- END MAIN CONTENT -->


<script>
function login() {
    let u = document.getElementById("username").value;
    let p = document.getElementById("password").value;

    if (u === "admin" && p === "12345") {
        alert("Login Successful!");
        document.getElementById("loginPage").style.display = "none";
        document.getElementById("mainContent").style.display = "block";
    } else {
        alert("Incorrect username or password!");
    }
}

// Show Login Page
function showLogin() {
    document.getElementById("loginPage").style.display = "block";
    document.getElementById("mainContent").style.display = "none";
}

// Show Website
function showWebsite() {
    document.getElementById("loginPage").style.display = "none";
    document.getElementById("mainContent").style.display = "block";
}

function submitFeedback() {
    let name = document.getElementById("name").value;
    let msg = document.getElementById("feedbackMsg").value;

    if (name === "" || msg === "") {
        alert("Please fill all fields!");
        return;
    }

    document.getElementById("thanks").innerText =
        "Thank you " + name + "! Your feedback is submitted.";

    document.getElementById("name").value = "";
    document.getElementById("feedbackMsg").value = "";
}
</script>

</body>
</html>
