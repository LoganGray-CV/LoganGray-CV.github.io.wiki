<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Math Test</title>
</head>
<body>

<!-- Start of the Math Test -->
<h1>Simple Math Test</h1>

<!-- Text field for user name -->
<label for="name">Enter your name:</label>
<input type="text" id="name" name="name" required><br><br>

<!-- Multiple Choice Questions -->
<h2>Multiple Choice Questions</h2>

<p>1. What is 5 + 3?</p>
<input type="radio" id="q1a" name="q1" value="6">
<label for="q1a">6</label><br>
<input type="radio" id="q1b" name="q1" value="8">
<label for="q1b">8</label><br>
<input type="radio" id="q1c" name="q1" value="10">
<label for="q1c">10</label><br><br>

<p>2. What is 12 &minus; 4?</p>
<input type="radio" id="q2a" name="q2" value="8">
<label for="q2a">8</label><br>
<input type="radio" id="q2b" name="q2" value="6">
<label for="q2b">6</label><br>
<input type="radio" id="q2c" name="q2" value="5">
<label for="q2c">5</label><br><br>

<p>3. What is 3 &times; 4?</p>
<input type="radio" id="q3a" name="q3" value="10">
<label for="q3a">10</label><br>
<input type="radio" id="q3b" name="q3" value="12">
<label for="q3b">12</label><br>
<input type="radio" id="q3c" name="q3" value="15">
<label for="q3c">15</label><br><br>

<!-- Word Problem -->
<h2>Word Problem</h2>
<p>If a train travels 60 miles in 1 hour, how long will it take to travel 180 miles?</p>
<label for="wordProblem">Your answer:</label><br>
<fieldset>
<legend>Answer Box</legend>
<input type="text" name="Answer"><br/>
</fieldset>

<!-- Submit Button -->
<h2>Submit Work</h2>
<button type="submit">Submit Test</button>

<!-- End of the Math Test -->
</body>
</html>