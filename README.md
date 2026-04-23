<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Website with Dark Mode</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            background-color: #f4f4f4;
            color: #000;
            transition: 0.3s;
        }

        header {
            background-color: #333;
            color: white;
            padding: 15px;
            text-align: center;
        }

        nav {
            background-color: #555;
            padding: 10px;
            text-align: center;
        }

        nav a {
            color: white;
            margin: 10px;
            text-decoration: none;
            font-weight: bold;
        }

        nav a:hover {
            color: yellow;
        }

        .container {
            padding: 20px;
        }

        footer {
            background-color: #333;
            color: white;
            text-align: center;
            padding: 10px;
            position: fixed;
            bottom: 0;
            width: 100%;
        }

        /* Dark Mode */
        .dark-mode {
            background-color: #121212;
            color: #ffffff;
        }

        .dark-mode header,
        .dark-mode footer {
            background-color: #1e1e1e;
        }

        .dark-mode nav {
            background-color: #2c2c2c;
        }

        .dark-mode nav a {
            color: #ddd;
        }

        /* Button */
        .toggle-btn {
            position: absolute;
            right: 20px;
            top: 15px;
            padding: 8px 12px;
            border: none;
            cursor: pointer;
            background: #fff;
            border-radius: 5px;
        }

        .dark-mode .toggle-btn {
            background: #333;
            color: #fff;
        }
    </style>
</head>

<body>

<header>
    <h1>Welcome to My Website</h1>
    <p>This is my first HTML site</p>
    <button class="toggle-btn" onclick="toggleDarkMode()">🌙</button>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#">About</a>
    <a href="#">Contact</a>
</nav>

<div class="container">
    <h2>Home</h2>
    <p>This is the main content of your website.</p>

    <h2>About</h2>
    <p>Write something about yourself here.</p>

    <h2>Contact</h2>
    <p>Email: your@email.com</p>
</div>

<footer>
    <p>© 2026 My Website</p>
</footer>

<script>
    function toggleDarkMode() {
        document.body.classList.toggle("dark-mode");
    }
</script>

</body>
</html>
