<!DOCTYPE html>
<html lang="en">
<head>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <h1>Golf Scorecard</h1>
    <table>
        <thead>
            <tr>
                <th>Round</th>
                <th>Ricky Domingo</th>
                <th>Jon Travern</th>
                <th>Jojo Sewer</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>1</td>
                <td><input type="number" placeholder="Score">2</td>
                <td><input type="number" placeholder="Score">4</td>
                <td><input type="number" placeholder="Score">7</td>
            </tr>
            <tr>
                <td>2</td>
                <td><input type="number" placeholder="Score">4</td>
                <td><input type="number" placeholder="Score">5</td>
                <td><input type="number" placeholder="Score">8</td>
            </tr>
            <tr>
                <td>3</td>
                <td><input type="number" placeholder="Score">5</td>
                <td><input type="number" placeholder="Score">5</td>
                <td><input type="number" placeholder="Score">7</td>
            </tr>
        </tbody>
    </table>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <h1>Baseball Scorecard</h1>
    <table>
        <thead>
            <tr>
                <th>Inning</th>
                <th>Katz</th>
                <th>Dogz</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>1</td>
                <td><input type="number" placeholder="Score">2</td>
                <td><input type="number" placeholder="Score">0</td>
            </tr>
            <tr>
                <td>2</td>
                <td><input type="number" placeholder="Score">4</td>
                <td><input type="number" placeholder="Score">0</td>
            </tr>
            <tr>
                <td>3</td>
                <td><input type="number" placeholder="Score">7</td>
                <td><input type="number" placeholder="Score">1</td>
            </tr>
        </tbody>
    </table>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <h1>Bowling Scorecard</h1>
    <table>
        <thead>
            <tr>
                <th>Frame</th>
                <th>Jimmethy</th>
                <th>Gleegan</th>
                <th>Chad</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>1</td>
                <td>9</td>
                <td>8</td>
                <td>2</td>
            </tr>
            <tr>
                <td>2</td>
                <td>8</td>
                <td>7/</td>
                <td>4</td>
            </tr>
            <tr>
                <td>3</td>
                <td>X</td>
                <td>7</td>
                <td>0</td>
            </tr>
        </tbody>
    </table>
</body>
</html>
<style>
body {
    font-family: Arial, sans-serif;
    background-color: #f4f4f4;
    text-align: center;
}

h1 {
    color: #333;
    margin-top: 20px;
}

table {
    width: 80%;
    margin: 20px auto;
    border-collapse: collapse;
    background-color: #fff;
}

th, td {
    padding: 10px;
    text-align: center;
    border: 1px solid #ddd;
}

th {
    background-color: #4CAF50;
    color: white;
}

td {
    background-color: #f2f2f2;
}

/* Pseudo-class for hover effect */
tr:hover {
    background-color: #ddd;
}

tr:nth-child(even) {
    background-color: #f9f9f9;
}
td:first-child {
    font-weight: bold;
}
table {
    box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
}
table {
    border-radius: 8px;
}