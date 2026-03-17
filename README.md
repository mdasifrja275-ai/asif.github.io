<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Personal Website</title>

<style>
    body {
        margin: 0;
        font-family: Arial, sans-serif;
        background: #0f172a;
        color: white;
    }

    header {
        text-align: center;
        padding: 50px 20px;
        background: linear-gradient(135deg, #3b82f6, #9333ea);
    }

    header h1 {
        margin: 0;
        font-size: 40px;
    }

    header p {
        margin-top: 10px;
        font-size: 18px;
    }

    nav {
        display: flex;
        justify-content: center;
        background: #1e293b;
        padding: 10px;
    }

    nav a {
        color: white;
        margin: 0 15px;
        text-decoration: none;
        font-weight: bold;
    }

    section {
        padding: 40px 20px;
        max-width: 900px;
        margin: auto;
    }

    .card {
        background: #1e293b;
        padding: 20px;
        border-radius: 10px;
        margin-bottom: 20px;
    }

    footer {
        text-align: center;
        padding: 20px;
        background: #020617;
    }
</style>

</head>

<body>

<header>
    <h1>👋 Hi, I'm Your Name</h1>
    <p>Student | Creator | Dreamer</p>
</header>

<nav>
    <a href="#about">About</a>
    <a href="#skills">Skills</a>
    <a href="#contact">Contact</a>
</nav>

<section id="about">
    <div class="card">
        <h2>About Me</h2>
        <p>
            Yahan apne baare me likho — tum kya karte ho, kya pasand hai,
            future goals kya hain.
        </p>
    </div>
</section>

<section id="skills">
    <div class="card">
        <h2>My Skills</h2>
        <ul>
            <li>HTML</li>
            <li>Gaming</li>
            <li>Editing</li>
        </ul>
    </div>
</section>

<section id="contact">
    <div class="card">
        <h2>Contact Me</h2>
        <p>Email: your@email.com</p>
        <p>Instagram: @yourusername</p>
    </div>
</section>

<footer>
    <p>© 2026 Your Name</p>
</footer>

</body>
</html>
