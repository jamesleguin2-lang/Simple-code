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
    <h1>SCIENCE, TECHNOLOGY, AND SOCIETY</h1>
    <p>presentation by: Buzon, James Ivan
    </p>
    <button class="toggle-btn" onclick="toggleDarkMode()">🌙</button>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#">About</a>
    <a href="#">Contact</a>
</nav>

<div class="container">
    <h1>STS?</h1>
    
    </p>Science, Technology, and Society (STS) is an interdisciplinary field that examines how scientific research and technological innovation interact with social, cultural, political, and economic forces. It asks two main questions: How does society shape science and technology, and how do science and technology shape society?<br><br>    

Modern biotechnology is one of the clearest STS battlegrounds. Technologies like gene therapy and GMOs promise to solve human problems — curing disease, ending hunger — but they also raise questions about risk, access, ethics, and control.<br><br></p>
   
    <h2>GMO</h2>
    
    <p>•Geneticaly Modified Organisms, Anyplant ,animal, microorganism,or other organism whose genetic makeup has been modified using recombinant DNA methods(alsocalled genesplicing,gene modification,or transgenic technology.</p>
    <img src="image1.jpg" width="300">
    <h2>CLONING</h2>
    <p>•Asexual reproduction of an organism using parent cell through genetic engineering. In 1996, the first-ever cloned animal, Dolly the Sheep, was born.<br><br>•Inessence,sincea clone has the exact genetic makeup as the original, a copied material is a replica.</p>
<img src="image2.jpg" width="300">
    <h2>Conclusion</h2>
    <p>Summarize your topic here.</p>

</div>

<footer>
    <p>© 2026 Buzon, James ivan website</p>
</footer>

<script>
    function toggleDarkMode() {
        document.body.classList.toggle("dark-mode");
    }
</script>

</body>
</html>
