<html>
<head>
    <title>Student Registration Form</title>

    <style>
        body {
            font-family: Arial;
            background-color: lightblue;
        }

        .container {
            width: 350px;
            margin: 30px auto;
            background: white;
            padding: 20px;
            border-radius: 10px;
        }

        h2 {
            text-align: center;
            color: blue;
        }

        label {
            font-weight: bold;
        }

        input, select, textarea {
            width: 100%;
            padding: 8px;
            margin: 8px 0 15px;
            box-sizing: border-box;
        }

        button {
            width: 100%;
            padding: 10px;
            background: blue;
            color: white;
            border: none;
            cursor: pointer;
        }

        button:hover {
            background: green;
        }
    </style>
</head>

<body>

<div class="container">

<h2>Student Registration</h2>

<form onsubmit="registerStudent(event)">

    <label>Student Name:</label>
    <input type="text" id="name" required>

    <label>Father's Name:</label>
    <input type="text" id="father" required>

    <label>Date of Birth:</label>
    <input type="date" id="dob" required>

    <label>Gender:</label>
    <select id="gender" required>
        <option value="">Select Gender</option>
        <option>Male</option>
        <option>Female</option>
        <option>Other</option>
    </select>

    <label>Email:</label>
    <input type="email" id="email" required>

    <label>Mobile Number:</label>
    <input type="tel" id="mobile"
           pattern="[0-9]{10}" required>

    <label>Course:</label>
    <select id="course" required>
        <option value="">Select Course</option>
        <option>B.Sc</option>
        <option>B.Com</option>
        <option>B.A</option>
        <option>B.Tech</option>
        <option>MCA</option>
    </select>

    <label>Address:</label>
    <textarea id="address" required></textarea>

    <button type="submit">Register</button>

</form>

<p id="message"></p>

</div>

<script>
function registerStudent(event) {
    event.preventDefault();

    let name = document.getElementById("name").value;

    document.getElementById("message").innerHTML =
        "Registration Successful! Welcome " + name;

    document.getElementById("message").style.color = "green";
}
</script>

</body>
</html>
