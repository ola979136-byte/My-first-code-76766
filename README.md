<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First Code</title>

    <style>
        body{
            background-color: #0f172a;
            color: white;
            font-family: Arial, sans-serif;
            text-align: center;
            padding-top: 100px;
        }

        h1{
            color: #38bdf8;
            font-size: 45px;
        }

        p{
            font-size: 20px;
        }

        button{
            padding: 12px 25px;
            border: none;
            border-radius: 10px;
            background: #38bdf8;
            color: white;
            font-size: 18px;
            cursor: pointer;
        }

        button:hover{
            background: #0284c7;
        }
    </style>
</head>
<body>

    <h1>Welcome to My First HTML Code 🚀</h1>

    <p>I am learning how to code with HTML, CSS and JavaScript.</p>

    <button onclick="showMessage()">Click Me</button>

    <script>
        function showMessage(){
            alert("Hello Emmanuel! Your first code is working 🎉");
        }
    </script>

</body>
</html>
