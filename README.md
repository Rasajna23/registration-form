<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Registration Form</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f5f5f5;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }
    form {
      background: white;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0px 4px 10px rgba(0,0,0,0.2);
      width: 300px;
    }
    label {
      display: block;
      margin: 10px 0 5px;
    }
    input {
      width: 100%;
      padding: 8px;
      margin-bottom: 15px;
      border: 1px solid #ccc;
      border-radius: 5px;
    }
    button {
      width: 100%;
      padding: 10px;
      background: #007BFF;
      color: white;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }
    button:hover {
      background: #0056b3;
    }
    .error {
      color: red;
      font-size: 12px;
    }
  </style>
</head>
<body>

  <form id="registrationForm">
    <h2>Registration</h2>
    
    <label for="name">Full Name</label>
    <input type="text" id="name" required>

    <label for="email">Email</label>
    <input type="email" id="email" required>

    <label for="dob">Date of Birth</label>
    <input type="date" id="dob" required>
    <p class="error" id="dobError"></p>

    <button type="submit">Register</button>
  </form>

  <script>
    const form = document.getElementById("registrationForm");
    const dobInput = document.getElementById("dob");
    const dobError = document.getElementById("dobError");

    // Load saved data from localStorage
    window.onload = () => {
      if(localStorage.getItem("formData")){
        const data = JSON.parse(localStorage.getItem("formData"));
        document.getElementById("name").value = data.name;
        document.getElementById("email").value = data.email;
        document.getElementById("dob").value = data.dob;
      }
    };

    // Function to calculate age
    function calculateAge(dob){
      const today = new Date();
      const birthDate = new Date(dob);
      let age = today.getFullYear() - birthDate.getFullYear();
      const monthDiff = today.getMonth() - birthDate.getMonth();
      if(monthDiff < 0 || (monthDiff === 0 && today.getDate() < birthDate.getDate())){
        age--;
      }
      return age;
    }

    // Form submit
    form.addEventListener("submit", (e) => {
      e.preventDefault();
      const name = document.getElementById("name").value;
      const email = document.getElementById("email").value;
      const dob = dobInput.value;

      const age = calculateAge(dob);

      if(age < 18 || age > 55){
        dobError.textContent = "Age must be between 18 and 55.";
        return;
      } else {
        dobError.textContent = "";
      }

      // Save to localStorage
      const formData = { name, email, dob };
      localStorage.setItem("formData", JSON.stringify(formData));

      alert("Registration Successful! Data saved.");
      form.reset();
    });
  </script>
</body>
</html>
