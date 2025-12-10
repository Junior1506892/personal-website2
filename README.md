<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Mugabe’s Sports News</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>Mugabe’s Sports News</h1>
    <p>Reliable Sports Updates</p>
    <button id="themeBtn">Dark / Light Mode</button>
</header>

<main>

    <section class="box">
        <h2>Latest Sports News</h2>
        <button onclick="toggleNews()">Show / Hide News</button>

        <div id="news">
            <article class="news">
                <h3>⚽ Football</h3>
                <p>The national league kicks off this weekend with exciting fixtures.</p>
            </article>

            <article class="news">
                <h3>🏀 Basketball</h3>
                <p>The City Stars win their third consecutive championship title.</p>
            </article>

            <article class="news">
                <h3>🏃 Athletics</h3>
                <p>Athletes prepare intensively for upcoming continental competitions.</p>
            </article>
        </div>
    </section>

    <section class="box">
        <h2>Subscribe for Updates</h2>
        <form id="subscribeForm">
            <label>Name:</label><br>
            <input type="text" id="name"><br><br>

            <label>Email:</label><br>
            <input type="email" id="email"><br><br>

            <button type="submit">Subscribe</button>
        </form>
        <p id="message"></p>
    </section>

</main>

<footer>
    <p>&copy; 2025 Mugabe’s Sports News</p>
</footer>

<script src="script.js"></script>
</body>
</html>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background-color: white;
    color: #0a1f44;
}

/* Header */
header {
    background-color: #0a1f44;
    color: white;
    text-align: center;
    padding: 20px;
}

/* Content box */
.box {
    margin: 20px;
    padding: 20px;
    border: 2px solid #0a1f44;
    border-radius: 10px;
    background-color: white;
}

/* Buttons */
button {
    background-color: #0a1f44;
    color: white;
    padding: 10px;
    border: none;
    cursor: pointer;
}

button:hover {
    background-color: #06152e;
}

/* News */
.news {
    margin-top: 15px;
    padding-left: 10px;
    border-left: 5px solid #0a1f44;
}

/* Footer */
footer {
    background-color: #0a1f44;
    color: white;
    text-align: center;
    padding: 10px;
}

/* Dark mode */
.dark-mode {
    background-color: #06152e;
    color: white;
}

.dark-mode .box {
    background-color: #0a1f44;
    color: white;
}
// Dark / Light Mode
document.getElementById("themeBtn").addEventListener("click", function () {
    document.body.classList.toggle("dark-mode");
});

// Show / Hide news
function toggleNews() {
    const news = document.getElementById("news");
    if (news.style.display === "none") {
        news.style.display = "block";
    } else {
        news.style.display = "none";
    }
}

// Form validation
document.getElementById("subscribeForm").addEventListener("submit", function (e) {
    e.preventDefault();

    const name = document.getElementById("name").value.trim();
    const email = document.getElementById("email").value.trim();
    const message = document.getElementById("message");

    if (name === "" || email === "") {
        message.textContent = "Please fill in all fields.";
        message.style.color = "red";
    } else {
        message.textContent = "Subscription successful! Thank you.";
        message.style.color = "green";
    }
});
