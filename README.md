<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Form Validation</title>
    <style>
        body
        {
           font-family: Arial, Helvetica, sans-serif;
           display: flex;
           justify-content: center;
           align-items: center;
           height: 100vh;
           background-color: aliceblue;
        }
        .container
        {
           background: white;
           padding: 50px;
           border-radius: 10px;
           width: 300px;
        }
        .error
        {
            color: red;
            font-size: 12px;
        }
        input
        {
            width: 100%;
            padding: 8px;
            margin: 5px 0;
            border: 1px solid #ccc;
            border-radius: 4px;
        }
        button
        {
           width: 100%;
           padding: 10px;
           background-color: #28a745;
           color: white;
           border: none;
           border-radius: 4px;
           cursor: pointer;
        }
        button:hover
        {
            background-color: #218838 ;
        }
    </style>
</head>
<body>
    <div class="container">
    <h2>Registeration Form </h2>
    <form id="myform" onsubmit="return validatefrom()">
        <label for="name">Name :</label>
        <input type="text" id="name" name="name">
        <span id="nameerror" class="error"></span>
        <br><br>
        <label for="moblie">Moblie Number :</label>
        <input type="text" id="mobile" name="mobile">
        <span id="mobileerror" class="error"></span>
        <br><br>
        <label for="email">Email :</label>
        <input type="text" id="email" name="email">
        <span id="emailerror" class="error"></span>
        <br><br>
        <label for="password">Password :</label>
        <input type="password" id="password" name="password">
        <span id="passworderror" class="error"></span>
        <br><br>
        <button type="submit">  Submit </button>
    </form>
    </div>

    <script>
        function validatefrom()
        {
            let isvalid = true;
            let name = document.getElementById("name").value;
            let nameerror = document.getElementById("nameerror");
            if(name.trim() === "")
        {
            nameerror.innerText = " Name is Required";
            isvalid = false;
        }
        else
        {
            nameerror.innerText = "";
        }
        
        let mobile = document.getElementById("mobile").value;
            let mobileerror = document.getElementById("mobileerror");
            let mobilepattern = /^[0-9]{10}$/;
            if(!mobilepattern.test(mobile))
            if(name.trim() === "")
        {
            mobileerror.innerText = " enter a validate 10 digit mobile number";
            isvalid = false;
        }
        else
        {
            mobileerror.innerText = "";
        }

            let email = document.getElementById("email").value;
            let emailerror = document.getElementById("emailerror");
            let emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
            if(!emailPattern.test(email))
        {
           emailerror.innerText = " enter a valid email ";
            isvalid = false;
        }
        else
        {
            emailerror.innerText = "";
        }
        
            let password = document.getElementById("password").value;
            let passworderror = document.getElementById("passworderror");
            
            if(password.length < 6)
        {
           passworderror.innerText = " must be atleast of 6 characters ";
            isvalid = false;
        }
        else
        {
            passworderror.innerText = "";
        }

        return isvalid;
        }
    </script>
</body>
</html>
