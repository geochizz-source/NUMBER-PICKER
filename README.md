<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Number Picker Game</title>
  <style>
    body { font-family: Arial; text-align: center; padding: 20px; }
    .number-btn { width:45px; margin:5px; font-size:16px; }
    #log { border-collapse:collapse; width:80%; margin:auto; margin-top:20px;}
    #log th, #log td { border: 1px solid #000; padding: 8px; }
  </style>
</head>
<body>
  <h1>Pick a Number 1–20</h1>
  <input type="text" id="name" placeholder="Enter your name" /><br><br>
  <div id="numbers"></div>
  <div id="answer" style="margin-top:20px;font-size:18px;font-weight:bold;"></div>
  <table id="log">
    <thead><tr><th>Name</th><th>Number</th><th>Answer</th></tr></thead>
    <tbody></tbody>
  </table>

<script>
  const answers = {
    "1": "10","2": "14","3": "2","4": "8","5": "17",
    "6": "11","7": "20","8": "19","9": "12","10": "3",
    "11": "9","12": "4","13": "18","14": "7","15": "13",
    "16": "6","17": "15","18": "16","19": "5","20": "1"
  };

  let available = Object.keys(answers);
  const numbersDiv = document.getElementById("numbers");
  const logBody = document.querySelector("#log tbody");
  const answerDiv = document.getElementById("answer");

  function renderButtons() {
    numbersDiv.innerHTML = "";
    available.forEach(n => {
      const btn = document.createElement("button");
      btn.textContent = n;
      btn.className = "number-btn";
      btn.onclick = () => pick(n);
      numbersDiv.appendChild(btn);
    });
  }

  function pick(n) {
    const name = document.getElementById("name").value.trim();
    if (!name) { alert("Enter your name"); return; }
    if (!available.includes(n)) { alert("Already picked!"); return; }
    available = available.filter(x => x !== n);
    renderButtons();
    const ans = answers[n];
    answerDiv.textContent = `Hi ${name}, your answer is: ${ans}`;
    const row = document.createElement("tr");
    row.innerHTML = `<td>${name}</td><td>${n}</td><td>${ans}</td>`;
    logBody.appendChild(row);
  }

  renderButtons();
</script>
</body>
</html>
