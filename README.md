
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Vithul Chand VP | Portfolio</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    background: #090d18;
    color: white;
    font-family: Arial, sans-serif;
    line-height: 1.6;
}

header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px 8%;
    background: #111827;
    position: sticky;
    top: 0;
    z-index: 10;
}

.logo {
    color: #60a5fa;
    font-size: 24px;
    font-weight: bold;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 20px;
}

nav a:hover {
    color: #60a5fa;
}

section {
    padding: 80px 10%;
}

.home {
    min-height: 85vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
}

.home h1 {
    font-size: clamp(35px, 7vw, 60px);
}

.home h2 {
    color: #60a5fa;
    font-size: 28px;
}

.home p {
    color: #a8b2c5;
    max-width: 550px;
    margin: 15px 0;
}

.btn {
    display: inline-block;
    background: #2563eb;
    color: white;
    padding: 12px 25px;
    border-radius: 8px;
    text-decoration: none;
    margin-top: 15px;
    width: fit-content;
}

.btn:hover {
    background: #1d4ed8;
}

.title {
    font-size: 32px;
    color: #60a5fa;
    margin-bottom: 25px;
}

.about p {
    color: #cbd5e1;
    max-width: 700px;
}

.skills, .projects {
    display: grid;
    grid-template-columns:
        repeat(auto-fit, minmax(180px, 1fr));
    gap: 20px;
}

.card {
    background: #111827;
    border: 1px solid #263449;
    padding: 25px;
    border-radius: 12px;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-7px);
    border-color: #60a5fa;
}

.card h3 {
    color: #60a5fa;
    margin-bottom: 10px;
}

.card p {
    color: #a8b2c5;
}

.contact p {
    margin: 10px 0;
}

.contact a {
    color: #60a5fa;
    text-decoration: none;
}

footer {
    text-align: center;
    background: #111827;
    padding: 20px;
    color: #94a3b8;
}

@media(max-width: 600px) {
    header {
        flex-direction: column;
        gap: 12px;
    }

    nav a {
        margin: 0 7px;
        font-size: 14px;
    }

    section {
        padding: 60px 7%;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">VITHUL.DEV</div>

    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<section class="home" id="home">
    <h2>Hello, I'm</h2>
    <h1>Vithul Chand VP</h1>
    <h2>Computer Engineering Student</h2>

    <p>
        I'm a passionate computer engineering student
        interested in programming, technology and
        software development.
    </p>

    <a href="#about" class="btn">Explore My Portfolio</a>
</section>

<section class="about" id="about">
    <h2 class="title">About Me</h2>

    <p>
        Hello! My name is Vithul Chand VP.
        I'm 20 years old and currently studying
        Computer Engineering.

        I enjoy learning programming languages,
        exploring new technologies and developing
        useful software projects.
    </p>
</section>

<section id="skills">
    <h2 class="title">My Skills</h2>

    <div class="skills">
        <div class="card">
            <h3>HTML</h3>
            <p>Web page development</p>
        </div>

        <div class="card">
            <h3>CSS</h3>
            <p>Web design and styling</p>
        </div>

        <div class="card">
            <h3>Python</h3>
            <p>Programming fundamentals</p>
        </div>

        <div class="card">
            <h3>C Programming</h3>
            <p>Logic and problem solving</p>
        </div>

        <div class="card">
            <h3>Java</h3>
            <p>Object oriented programming</p>
        </div>

        <div class="card">
            <h3>MySQL</h3>
            <p>Database management</p>
        </div>
    </div>
</section>

<section id="projects">
    <h2 class="title">My Projects</h2>

    <div class="projects">
        <div class="card">
            <h3>Student Management System</h3>
            <p>A system to manage student information.</p>
        </div>

        <div class="card">
            <h3>Portfolio Website</h3>
            <p>My personal portfolio using HTML and CSS.</p>
        </div>

        <div class="card">
            <h3>Mini Projects</h3>
            <p>Academic and programming projects.</p>
        </div>
    </div>
</section>

<section class="contact" id="contact">
    <h2 class="title">Contact Me</h2>

    <p>Let's connect and work together!</p>

    <p>
        GitHub:
        <a href="https://github.com/vithulx99-ops">
            Visit My GitHub
        </a>
    </p>

    <p>Location: Kerala, India</p>
</section>

<footer>
    <p>© 2026 Vithul Chand VP | All Rights Reserved</p>
</footer>

</body>
</html>
