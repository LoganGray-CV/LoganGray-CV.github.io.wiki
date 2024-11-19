<!DOCTYPE html>
<html lang="en">
<head>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <div class="container">
        <h1 class="title">US History Review: Important Events</h1>
        <div class="card-container">
            <div class="card">
                <div class="front">
                    <p>
                        When was the Pueblo Revolt?
                    </p>
                </div>
                <div class="back">
                    <p>
                        1980
                    </p>
                </div>
            </div>
            <div class="card">
                <div class="front">
                    <p>
                        Which act influenced the Boston Tea Party?
                    </p>
                </div>
                <div class="back">
                    <p>
                        The Tea Act.
                    </p>
                </div>
            </div>
            <div class="card">
                <div class="front">
                    <p>
                        Who was the 16th president?
                    </p>
                </div>
                <div class="back">
                    <p>
                        Abraham Lincoln.
                    </p>
                </div>
            </div>
            <div class="card">
                <div class="front">
                    <p>
                        Who was the first President of the United States?
                    </p>
                </div>
                <div class="back">
                    <p>
                        George Washington.
                    </p>
                </div>
            </div>
            <div class="card">
                <div class="front">
                    <p>
                        Who did the United States have conflict with during the American Revolution?
                    </p>
                </div>
                <div class="back">
                    <p>
                        Great Britain.
                    </p>
                </div>
            </div>
            <div class="card">
                <div class="front">
                    <p>
                        Which war came after World War II that involved the US and Russia?
                    </p>
                </div>
                <div class="back">
                    <p>
                        The Cold War.
                    </p>
                </div>
            </div>
            <div class="card">
                <div class="front">
                    <p>
                        True or False: Federalists believe in centralization?
                    </p>
                </div>
                <div class="back">
                    <p>
                        True.
                    </p>
                </div>
            </div>
            <div class="card">
                <div class="front">
                    <p>
                        Who discovered America??
                    </p>
                </div>
                <div class="back">
                    <p>
                        Christopher Colombus.
                    </p>
                </div>
            </div>
        </div>
    </div>
</body>
</html>
<style>
    {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
    }
    body {
        font-family: Arial, sans-serif;
        background-color: #f0f0f0;
        display: flex;
        justify-content: center;
        align-items: center;
        height: 100vh;
        flex-direction: column;
    }
    .container {
        text-align: center;
    }
    .title {
        font-size: 36px;
        margin-bottom: 30px;
        animation: fadeInTitle 2s ease-out;
    }
    .card-container {
        display: grid;
        grid-template-columns: repeat(4, 1fr);
        gap: 20px;
        width: 80%;
        margin: 0 auto;
    }
    @media (max-width: 1200px) {
        .card-container {
            grid-template-columns: repeat(3, 1fr);
        }
    }
    @media (max-width: 800px) {
        .card-container {
            grid-template-columns: repeat(2, 1fr);
        }
    }
    @media (max-width: 500px) {.card-container {grid-template-columns: 1fr;}
         
    }
    .card {
        width: 150px;
        height: 200px;
        background-color: #fff;
        border: 2px solid #ddd;
        border-radius: 10px;
        overflow: hidden;
        position: relative;
        transform-style: preserve-3d;
        transition: transform 0.5s ease-in-out;
    }
    .card:hover {
        transform: rotateY(180deg);
    }
    .front, .back {
        position: absolute;
        width: 100%;
        height: 100%;
        backface-visibility: hidden;
        display: flex;
        justify-content: center;
        align-items: center;
        font-size: 18px;
        padding: 10px;
        text-align: center;
    }
    .front {
        background-color: #f9f9f9;
    }
    .back {
        background-color: #ffeb3b;
        color: #333;
        transform: rotateY(180deg);
        /* Initially hide the back by rotating it */
        opacity: 0;
        visibility: hidden;
        transition: opacity 0.3s ease, visibility 0.3s ease, transform 0.5s ease;
    }
    .card:hover .back {
        opacity: 1;
        visibility: visible;
        transform: rotateY(0);
    }
    .card .back p {
        transform: rotateY(180deg);
    }
    @keyframes fadeInTitle {
        0% {
            opacity: 0;
            transform: translateY(-30px);
        }
        100% {
            opacity: 1;
            transform: translateY(0);
        }
    }
</style>