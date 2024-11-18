<!DOCTYPE html>
<html lang="en">
<head>
    <link rel="stylesheet" href="styles.css"> <!-- Link to external stylesheet -->
</head>
<body>
    <header>
        <h1>How to Embed a YouTube Video into Your Website</h1>
    </header>
    <section class="tutorial">
        <h2>Step 1: Find the Video You Want to Embed</h2>
        <p>Go to YouTube and search for the video you'd like to embed. For this tutorial, we'll use a public, educational video.</p>
        <div class="screenshot">
            <img src="https://github.com/user-attachments/assets/335f86fe-2a2c-43a3-adea-ce8a824f98dd" width=600 height=470  alt="Screenshot of YouTube search" />
        </div>
        <h2>Step 2: Click on the "Share" Button Below the Video</h2>
        <p>Click the "Share" button located below the video player to bring up the sharing options.</p>
        <div class="screenshot">
            <img src="https://github.com/user-attachments/assets/513f7491-a2f9-4c5f-aa67-613e46f061e8" width=600 height=470 alt="Screenshot of YouTube Share button" />
        </div>
        <h2>Step 3: Select "Embed" from the Share Options</h2>
        <p>After clicking "Share," select the "Embed" option to get the HTML code needed for embedding the video.</p>
        <div class="screenshot">
            <img src="https://github.com/user-attachments/assets/b1616c2a-c2ce-4c7f-b2e9-5241ad7b0fb6" width=600 height=470  alt="Screenshot of the Embed option in YouTube share menu" />
        </div>
        <h2>Step 4: Copy the Embed Code</h2>
        <p>The embed code will appear in a box. Click "Copy" to copy the code to your clipboard.</p>
        <div class="screenshot">
            <img src="https://github.com/user-attachments/assets/c6651b78-cea4-4382-8529-0800b2c921d0" width=600 height=470 alt="Screenshot of copied embed code" />
        </div>
        <h2>Step 5: Insert the Embed Code into Your Website's HTML</h2>
        <p>Open your website's HTML file in a text editor (e.g., Visual Studio Code) and paste the copied embed code where you want the video to appear.</p>
        <pre>
<iframe width="560" height="315" src="https://www.youtube.com/embed/OOy764mDtiA?si=TW4ZrdchVvY9Ia1m" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
        </pre>
        <div class="screenshot">
            <img src="https://github.com/user-attachments/assets/953f9a23-3488-4215-a166-628c633cea05" width=600 height=470  alt="Screenshot of the embed code inserted into HTML" />
        </div>
        <h2>Step 6: Save and Open the HTML File</h2>
        <p>Save your HTML file and open it in your browser to see the embedded video in action.</p>
    </section>
    <section class="video-example">
        <h2>Example of the Embedded Video:</h2>
       <iframe width="560" height="315" src="https://www.youtube.com/embed/OOy764mDtiA?si=R-C24SDvKlAz35IJ" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
    </section>
    <footer>
        <p>Created as a tutorial for embedding a YouTube video.</p>
    </footer>
</body>
</html>

CSS Code (styles.css):
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
    background-color: #f4f4f4;
    color: #333;
}

header {
    background-color: #007BFF;
    color: white;
    text-align: center;
    padding: 20px;
}

h1 {
    margin: 0;
}

/* Tutorial Section Styles */
.tutorial {
    max-width: 800px;
    margin: 20px auto;
    padding: 20px;
    background-color: white;
    border-radius: 8px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

h2 {
    font-size: 1.5em;
    color: #007BFF;
}

p {
    line-height: 1.6;
}

.screenshot {
    text-align: center;
    margin: 20px 0;
}

.screenshot img {
    max-width: 100%;
    height: auto;
    border-radius: 8px;
}

/* Preformatted Code Styles */
pre {
    background-color: #f0f0f0;
    padding: 15px;
    border-radius: 8px;
    overflow-x: auto;
}

/* Video Embed Styles */
.video-example {
    text-align: center;
    margin: 40px 0;
}

/* Footer Styles */
footer {
    text-align: center;
    padding: 20px;
    background-color: #333;
    color: white;
    font-size: 0.9em;
}
</style>

















