<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header>
        <h1>Meet Our Team</h1>
        <nav>
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About Us</a></li>
                <li><a href="#projects">Projects</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>
        <div class="member">
            <img src="https://img.freepik.com/premium-photo/wise-old-dog-with-lifetime-stories_889056-35766.jpg" alt="Dog" class="member-photo" width="250" height="250">
            <h2>HiggleBottoms</h2>
            <p>HiggleBottoms: Team elder, Quiet, yet quite witty. Occasionally throws up. Writes short novels when he's in the bathroom.</p>
        </div>
        <div class="member">
            <img src="https://pics.craiyon.com/2023-11-26/obpycAqCQh6n6IYBSCGJCQ.webp" alt="Cat" class="member-photo" width="250" height="250">
            <h2>Misses Kisses</h2>
            <p>Misses Kisses: The money gatherer. Always "knows a guy." Crucial to creating the budget for team inquiries.</p>
        </div>
        <div class="member">
            <img src="https://live.staticflickr.com/6111/6347300775_18ce81f144_b.jpg" alt="Parrot" class="member-photo"  width="250" height="250">
            <h2>ZipZip Chumberbuns</h2>
            <p>ZipZip Chumberbuns: Communications expert. Sometimes needs to stop speaking but very entertaining and has good ideas. Been in 16 different fights.</p>
        </div>
        <div class="member">
            <img src="https://t4.ftcdn.net/jpg/06/77/97/91/360_F_677979182_9yAgZzUaDwir13h0d9uLvCYdKyxjzFRV.jpg" alt="Hamster" class="member-photo" width="250" height="250">
          <h2>Doot</h2>
            <p>Doot: Team strategist. Keeps everyone in check. Knows how to get things done. !</p>
        </div>
    </div>
    <footer>
        <p>&copy; 2024 Team Fun</p>
    </footer>
</body>
</html>
<style>
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
}

header {
    background-color: #4CAF50;
    color: white;
    padding: 10px 0;
    text-align: center;
}

nav ul {
    list-style-type: none;
    padding: 0;
}

nav ul li {
    display: inline;
    margin: 0 15px;
}

.team {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    margin: 20px;
}

.member {
    width: 200px;
    margin: 10px;
    border: 1px solid #ccc;
    border-radius: 5px;
    overflow: hidden;
    position: relative; 
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.member img {
    width: 100%;
    height: auto;
}

.member h2 {
    text-align: center;
    margin: 10px 0;
}

.member p {
    padding: 0 10px;
}

footer {
    text-align: center;
    padding: 20px 0;
    background-color: #4CAF50;
    color: white;
    position: relative; 
}
</style>