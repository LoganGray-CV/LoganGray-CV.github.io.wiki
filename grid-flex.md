<!DOCTYPE html>
<html lang="en">
<head>
  <link rel="stylesheet" href="css/style.css">
</head>
<body>
  <div class="grid-container">
    <!-- Section 1: Name and Puzzle Name -->
    <section class="name-and-puzzle">
      <h1>Snowman Puzzle</h1>
      <h3>Name: Fraw Steve</h3>
      <h3>Puzzle: Snowmen</h3>
    </section>
    <!-- Section 2: Puzzle Container (Flexbox) -->
    <section class="puzzle-container">
      <div class="flex-puzzle">
        <img src="https://github.com/user-attachments/assets/9b36cb3c-fed5-49b3-b619-54ac14afcd72" alt="Puzzle Piece 1" class="puzzle-piece">
        <img src="https://github.com/user-attachments/assets/dadbe203-665f-4a6d-a844-0ae04d6865ee" alt="Puzzle Piece 2" class="puzzle-piece">
        <img src="https://github.com/user-attachments/assets/c20f19f5-68f1-4ccf-aea8-25a7b08954e3" alt="Faulty Piece" class="puzzle-piece">
        <img src="https://github.com/user-attachments/assets/5e81a273-3941-43f0-9701-664ac6aaa435" alt="Puzzle Piece 4" class="puzzle-piece">
        <img src="https://github.com/user-attachments/assets/dade6eb5-c74c-434d-8403-49d4b57bd634" alt="Puzzle Piece 5" class="puzzle-piece">
        <img src="https://github.com/user-attachments/assets/27247f36-20bc-43ba-b35f-9d162002936c" alt="Puzzle Piece 6" class="puzzle-piece">
        <img src="https://github.com/user-attachments/assets/a7cb2d41-4103-4731-91ee-abc4576aeb95" alt="Puzzle Piece 7" class="puzzle-piece">
        <img src="https://github.com/user-attachments/assets/b625e467-b868-49b1-bb44-7cf39259adb8" alt="Puzzle Piece 10" class="puzzle-piece">
        <img src="https://github.com/user-attachments/assets/1cd8fec0-d789-4311-96ce-157463ef8ea3" alt="Puzzle Piece 8" class="puzzle-piece">
        <img src="https://github.com/user-attachments/assets/8e214581-c1d4-4f78-a074-c582c1db5a05" alt="Puzzle Piece 9" class="puzzle-piece">
        <img src="https://github.com/user-attachments/assets/b625e467-b868-49b1-bb44-7cf39259adb8" alt="Puzzle Piece 10" class="puzzle-piece">
        <img src="https://github.com/user-attachments/assets/b8c44e76-4bb8-4057-a827-7e2a039d239d" alt="Puzzle Piece 11" class="puzzle-piece">
        <img src="https://github.com/user-attachments/assets/374c95d4-4e9c-4f52-82b5-72eac83787f7" alt="Puzzle Piece 12" class="puzzle-piece">
        <img src="https://github.com/user-attachments/assets/d020b48c-76c5-435d-8aea-80a17b7baa78" alt="Puzzle Piece 13" class="puzzle-piece">
      </div>
    </section>
    <!-- Section 3: Date -->
    <section class="date">
      <h4>Assignment Date: November 4, 2024</h4>
    </section>
  </div>
</body>
</html>
<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
.grid-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  grid-template-rows: auto 1fr auto;
  gap: 20px;
  padding: 20px;
}
.name-and-puzzle {
  grid-column: 1 / -1;
  text-align: center;
  background-color: #f4f4f4;
  padding: 20px;
  border-radius: 10px;
}
.puzzle-container {
  grid-column: 1 / -1;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: #e3e3e3;
  padding: 20px;
  border-radius: 10px;
}
.date {
  grid-column: 1 / -1;
  text-align: center;
  background-color: #f4f4f4;
  padding: 20px;
  border-radius: 10px;
}
.flex-puzzle {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  gap: 10px;
}
.puzzle-piece {
  width: 100px;
  height: 100px;
  object-fit: cover;
  border: 2px solid #333;
  border-radius: 5px;
}
.puzzle-piece.faulty {
  display: none;
}
h1, p {
  font-family: 'Arial', sans-serif;
  color: #333;
}
</style>