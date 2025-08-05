<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <style>
        body{
            background-color: rgb(192, 239, 223);
        }
        main{
            background-color: rgba(254, 252, 252, 0.995);
            width: 500px;
            margin-left: 35%;
            margin-top: 100px;
            border-radius: 20px;
        }
        main h1{
            color: blue;
            text-align: center;
        }
        main input{
            border-radius: 9px;
            border-color: blue;
            width: 60%;
            margin-left: 10%;
            margin-right: 20px;
        }
        main #btn1{
            background-color: blue;
            color: white;
            border-radius: 5px;
        }
        .strike{
            text-decoration: line-through;
            color: rgba(128, 128, 128, 0.489);
        }
        ul{
            list-style: none;
        }
        #btn2{
            border-color: rgba(128, 128, 128, 0.011);
            margin-right: 20px;
        }
        #btn3{
            background-color: red;
            color: white;
            border-radius: 9px;
            margin-left: 265px;
        }
        hr{
            color: rgba(202, 196, 196, 0.119);
            width: 80%;
        }
    </style>
</head>
<body>
    <main>
        <br>
        <h1>Task Manager</h1>
        <input type="text" id="input" placeholder="What do you want to do?">
        <button id="btn1" onclick="add()">Add Task</button><br><br>
        <ul id="ul"></ul>
    </main>
    <script>
        let input=document.getElementById("input")
        let ul=document.getElementById("ul")
        function add(){
            let list=document.createElement("li")
            list.innerHTML="<button id='btn2' onclick='toggleStrike()'>✅</button>"+input.value+"<button id='btn3' onclick='remove()'>Remove</button><br><hr><br>"
            ul.append(list)
            input.value = "";
        }
        function remove(){
            event.target.parentElement.remove()
        }
        function toggleStrike() {
            event.target.parentElement.classList.toggle('strike');
       }

    </script>
</body>
</html># To-do-list
A Simple To-do list created using HTML, CSS and JavaScript.
