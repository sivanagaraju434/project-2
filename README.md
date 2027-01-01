# project-2

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Task Management App</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="container">
        <header>
            <h1>My Task Manager</h1>
            <p>Organize your day, achieve your goals!</p>
        </header>

        <div class="task-input">
            <input type="text" id="taskInput"
                placeholder="Enter your task...">
            <button id="addBtn">Add Task</button>
        </div>

        <div class="filters">
            <button data-filter="all">All</button>
            <button data-filter="pending">Pending</button>
            <button data-filter="completed">Completed</button>
        </div>

        <ul id="taskList"></ul>

        <p id="taskCount">Total Tasks: 0</p>
    </div>

    <script src="script.js"></script>
</body>
</html>
