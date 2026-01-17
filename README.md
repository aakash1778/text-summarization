# text-summarization
An NLP-based text summarization system that uses Python and ML algorithms to generate short, relevant summaries from large text data.
FRONT END (HTML)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Text Summarizer</title>
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <div class="container">
    <h1>Text Summarizer</h1>
    <textarea id="inputText" placeholder="Paste your text here..."></textarea>
    <button onclick="summarizeText()">Summarize</button>
    <h2>Summary:</h2>
    <div id="summaryOutput"></div>
  </div>
  <script src="script.js"></script>
</body>
</html>
JS
function summarizeText() {
    const inputText = document.getElementById("inputText").value;
  
    fetch("http://127.0.0.1:5000/summarize", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ text: inputText })
    })
      .then(response => response.json())
      .then(data => {
        document.getElementById("summaryOutput").innerText = data.summary;
      })
      .catch(err => {
        document.getElementById("summaryOutput").innerText = "Error: " + err;
      });
  }
  CSS
  body {
    font-family: sans-serif;
    background-color: #f4f4f4;
    padding: 20px;
  }
  
  .container {
    max-width: 700px;
    margin: auto;
  }
  
  textarea {
    width: 100%;
    height: 200px;
    padding: 10px;
  }
  
  button {
    margin-top: 15px;
    padding: 10px 20px;
    background-color: #0077cc;
    color: white;
    border: none;
  }
  
  #summaryOutput {
    margin-top: 20px;
    padding: 15px;
    background: #eee;
  }
  
    

