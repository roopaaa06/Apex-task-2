<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Task 2 – Intermediate Web Dev</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    /* Reset and base styles */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    body {
      font-family: 'Segoe UI', sans-serif;
      background-color: #f4f6f8;
      color: #333;
    }

    /* Navigation */
    header {
      background-color: #0077cc;
      color: white;
      padding: 20px;
      text-align: center;
    }
    nav {
      display: flex;
      justify-content: center;
      gap: 20px;
      margin-top: 10px;
    }
    nav a {
      color: white;
      text-decoration: none;
      font-weight: bold;
    }

    /* Layout */
    .container {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
      gap: 30px;
      padding: 40px;
    }

    /* Contact Form */
    form {
      background: white;
      padding: 25px;
      border-radius: 8px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }
    form h2 {
      margin-bottom: 20px;
      color: #0077cc;
    }
    input, textarea {
      width: 100%;
      padding: 12px;
      margin-bottom: 15px;
      border: 1px solid #ccc;
      border-radius: 4px;
      font-size: 1rem;
    }
    button {
      background-color: #0077cc;
      color: white;
      border: none;
      padding: 10px 20px;
      border-radius: 4px;
      cursor: pointer;
      font-size: 1rem;
    }
    button:hover {
      background-color: #005fa3;
    }

    /* To-Do List */
    .todo-section {
      background: white;
      padding: 25px;
      border-radius: 8px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }
    .todo-section h2 {
      color: #0077cc;
      margin-bottom: 20px;
    }
    .todo-input {
      display: flex;
      gap: 10px;
      margin-bottom: 15px;
    }
    .todo-input input {
      flex: 1;
      padding: 10px;
      font-size: 1rem;
    }
    ul {
      list-style: none;
      padding: 0;
    }
    li {
      background: #e0e7ef;
      margin: 10px 0;
      padding: 10px;
      border-radius: 4px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    /* Footer */
    footer {
      text-align: center;
      padding: 20px;
      background-color: #eee;
      font-size: 0.9em;
    }

    @media (max-width: 600px) {
      nav {
        flex-direction: column;
      }
    }
  </style>
</head>
<body>

  <header>
    <h1>Intermediate Web Development – Task 2</h1>
    <nav>
      <a href="#contact">Contact Form</a>
      <a href="#todo">To-Do List</a>
    </nav>
  </header>

  <div class="container">
    <!-- Contact Form -->
    <form id="contactForm">
      <h2 id="contact">Contact Us</h2>
      <input type="text" id="name" placeholder="Your Name" required>
      <input type="email" id="email" placeholder="Your Email" required>
      <textarea id="message" rows="5" placeholder="Your Message" required></textarea>
      <button type="submit">Submit</button>
    </form>

    <!-- To-Do List -->
    <div class="todo-section">
      <h2 id="todo">To-Do List</h2>
      <div class="todo-input">
        <input type="text" id="taskInput" placeholder="Enter a task">
        <button onclick="addTask()">Add</button>
      </div>
      <ul id="taskList"></ul>
    </div>
  </div>

  <footer>
    &copy; 2025 Reddi | Built with ❤️ using HTML, CSS & JavaScript
  </footer>

  <script>
    // Form Validation
    document.getElementById("contactForm").addEventListener("submit", function(e) {
      e.preventDefault();
      const name = document.getElementById("name").value.trim();
      const email = document.getElementById("email").value.trim();
      const message = document.getElementById("message").value.trim();
      const emailPattern = /^[^ ]+@[^ ]+\.[a-z]{2,3}$/;

      if (!name || !email || !message) {
        alert("Please fill in all fields.");
        return;
      }

      if (!emailPattern.test(email)) {
        alert("Please enter a valid email address.");
        return;
      }

      alert("Thank you, " + name + "! Your message has been sent.");
      this.reset();
    });

    // To-Do List with Local Storage
    const taskInput = document.getElementById("taskInput");
    const taskList = document.getElementById("taskList");

    function addTask() {
      const taskText = taskInput.value.trim();
      if (taskText === "") return;

      const taskItem = document.createElement("li");
      taskItem.innerHTML = `${taskText} <button onclick="removeTask(this)">Remove</button>`;
      taskList.appendChild(taskItem);
      saveTasks();
      taskInput.value = "";
    }

    function removeTask(button) {
      button.parentElement.remove();
      saveTasks();
    }

    function saveTasks() {
      const tasks = [];
      document.querySelectorAll("#taskList li").forEach(li => {
        tasks.push(li.firstChild.textContent.trim());
      });
      localStorage.setItem("tasks", JSON.stringify(tasks));
    }

    function loadTasks() {
      const storedTasks = JSON.parse(localStorage.getItem("tasks") || "[]");
      storedTasks.forEach(task => {
        const li = document.createElement("li");
        li.innerHTML = `${task} <button onclick="removeTask(this)">Remove</button>`;
        taskList.appendChild(li);
      });
    }

    window.onload = loadTasks;
  </script>

</body>
</html>
