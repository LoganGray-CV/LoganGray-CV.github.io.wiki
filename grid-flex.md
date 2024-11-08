<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CSS Puzzle</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
<!-- Grid layout for sections -->
<div class="grid-container">
    <header>
        <h1>Super Snowman Puzzle</h1>
        <p>Puzzle: Snowmen</p>
        <p>Date: November 4, 2024</p>
    </header>
    <!-- Flex container for the puzzle -->
    <section class="puzzle-container">
        <div class="puzzle-piece piece1"></div>
        <div class="puzzle-piece piece2"></div>
        <div class="puzzle-piece piece3"></div>
        <div class="puzzle-piece piece4"></div>
        <div class="puzzle-piece piece5"></div>
        <div class="puzzle-piece piece6"></div>
        <div class="puzzle-piece piece7"></div>
        <div class="puzzle-piece piece8"></div>
        <div class="puzzle-piece piece9"></div>
    </section>
    <footer>
        <p>Assignment completed with CSS Grid and Flexbox.</p>
    </footer>
</div>
</body>
</html>
<style>
{
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
.grid-container {
    display: grid;
    grid-template-columns: 1fr;
    grid-template-rows: auto 1fr auto;
    gap: 20px;
    padding: 20px;
}
header {
    text-align: center;
}
h1 {
    font-size: 2rem;
    margin-bottom: 10px;
}
p {
    font-size: 1.2rem;
}
.puzzle-container {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    justify-content: center;
}
.puzzle-piece {
    width: 100px;
    height: 100px;
    background-size: cover;
    background-position: center;
}
.piece1 {
  ;
}
.piece2 {
   ;
}
.piece3 {
    background-image: url('https://github.com/user-attachments/assets/68f2cb6e-fc91-42be-81ee-076d1cfe8564');
}
.piece4 {
    background-image: url('images/piece4.jpg');
}
.piece5 {
    background-image: url('images/piece5.jpg');
}

.piece6 {
    background-image: url('images/piece6.jpg');
}
.piece7 {
    background-image: url('images/piece7.jpg');
}

.piece8 {
    background-image: url('images/piece8.jpg');
}
.piece9 {
    background-image: url('images/piece9.jpg');
    display: none;
}
footer {
    text-align: center;
    font-size: 1rem;
}
</style>