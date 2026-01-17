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
  
    
BACK END
from flask import Flask, request, jsonify
from flask_cors import CORS
from transformers import pipeline

app = Flask(__name__)
CORS(app)

summarizer = pipeline("summarization")

@app.route("/summarize", methods=["POST"])
def summarize():
    data = request.get_json()
    text = data.get("text", "")
    if not text.strip():
        return jsonify({"summary: text: This is a sample text to be summarized by the AI model."})
    try:
        summary = summarizer(text, max_length=100, min_length=30, do_sample=False)
        return jsonify({"summary": summary[0]["summary_text"]})
    except Exception as e:
        return jsonify({"summary": f"Error: {str(e)}"})

if __name__ == "__main__":
    app.run(debug=True)
//
import nltk
import heapq
import re
from nltk.tokenize import sent_tokenize, word_tokenize
from nltk.corpus import stopwords

# Download required NLTK resources
nltk.download("punkt")
nltk.download("stopwords")

def summarize_text(text, num_sentences=2):
    # Tokenize sentences
    sentences = sent_tokenize(text)

    # If text is too short, return it as is
    if len(sentences) <= num_sentences:
        return text  

    # Clean and tokenize words
    word_frequencies = {}
    stop_words = set(stopwords.words("english"))

    for sentence in sentences:
        words = word_tokenize(re.sub(r'[^a-zA-Z]', ' ', sentence.lower()))
        for word in words:
            if word not in stop_words:
                word_frequencies[word] = word_frequencies.get(word, 0) + 1

    # Normalize frequencies
    max_freq = max(word_frequencies.values(), default=1)
    for word in word_frequencies:
        word_frequencies[word] /= max_freq

    # Score sentences
    sentence_scores = {}
    for sentence in sentences:
        for word in word_tokenize(sentence.lower()):
            if word in word_frequencies:
                sentence_scores[sentence] = sentence_scores.get(sentence, 0) + word_frequencies[word]

    # Select top sentences
    summary_sentences = heapq.nlargest(num_sentences, sentence_scores, key=sentence_scores.get)
    return " ".join(summary_sentences)

# Example Usage
text = """ give intput """

summary = summarize_text(text, num_sentences=2)

print("\n🔹 Original Text:")
print(text)
print("\n🔹 Summarized Text:")
print(summary) 
