# brainrotgameadrain
game to play brainrot stuff 
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Brainrot Quiz — Certified Ohio Edition</title>
  <style>
    :root{--bg:#0f0f12;--card:#111217;--accent:#ff5c8a;--muted:#9aa0a6;--glass:rgba(255,255,255,0.03)}
    body{font-family:Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial; background:linear-gradient(180deg,#071021 0%, #0b0b0d 100%);color:#e6eef6;margin:0;padding:32px;display:flex;align-items:center;justify-content:center;min-height:100vh}
    .wrap{width:960px;max-width:96%;}
    header{display:flex;align-items:center;gap:16px;margin-bottom:18px}
    h1{margin:0;font-size:20px}
    p.lead{margin:0;color:var(--muted);font-size:13px}
    .card{background:var(--card);border-radius:12px;padding:20px;box-shadow:0 6px 30px rgba(2,6,23,0.8);}
    .question{display:grid;grid-template-columns:320px 1fr;gap:18px;align-items:center}
    .q-img{width:100%;height:220px;display:flex;align-items:center;justify-content:center;background:var(--glass);border-radius:8px;overflow:hidden;border:1px solid rgba(255,255,255,0.03)}
    .q-img img{max-width:100%;max-height:100%;object-fit:contain}
    .choices{display:flex;flex-direction:column;gap:10px}
    .choice{background:transparent;border:1px solid rgba(255,255,255,0.04);padding:12px;border-radius:8px;cursor:pointer;transition:all .15s;text-align:left}
    .choice:hover{transform:translateY(-3px);box-shadow:0 6px 20px rgba(0,0,0,0.6)}
    .choice.correct{border-color:rgba(46,204,113,0.9);background:linear-gradient(90deg, rgba(46,204,113,0.06), transparent)}
    .choice.wrong{border-color:rgba(255,99,132,0.9);background:linear-gradient(90deg, rgba(255,99,132,0.04), transparent)}
    .meta{display:flex;gap:8px;align-items:center;margin-top:12px}
    button{background:var(--accent);border:0;padding:10px 14px;color:white;border-radius:8px;cursor:pointer}
    footer{display:flex;justify-content:space-between;align-items:center;margin-top:14px}
    small{color:var(--muted)}
    .hidden{display:none}
    .center{display:flex;align-items:center;gap:8px}
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="card" style="padding:12px 14px;display:flex;gap:12px;align-items:center">
        <strong style="font-size:14px">Brainrot Quiz</strong>
        <small class="lead">Certified Ohio Edition — deep cuts + niche answers</small>
      </div>
    </header>

    <div class="card" id="quizCard">
      <div id="questionArea"></div>
      <footer>
        <div class="center"><small id="qCounter"></small></div>
        <div style="display:flex;gap:8px">
          <button id="prevBtn">Prev</button>
          <button id="nextBtn">Next</button>
          <button id="restartBtn" class="hidden">Restart</button>
        </div>
      </footer>
    </div>

    <div style="height:10px"></div>
    <div style="text-align:center;color:var(--muted);font-size:12px">Drop your images in an <code>images/</code> folder next to this file and name them q1.jpg, q2.jpg, etc.
      <div style="margin-top:6px">To publish on GitHub Pages: push this file as <code>index.html</code> in a repo and enable Pages in repo settings.</div>
    </div>
  </div>

<script>
/* ===== brainrot quiz data =====
   Replace images/images with your own files. Filenames used in data below
   (q1.jpg, q2.jpg, q3.jpg, q4.jpg, q5.jpg, q6.jpg).

   Each question has: text, image, choices[], correct (index)
*/
const questions = [
  {
    id: 'q1',
    text: 'Finish the line: "Adrian, explain our friend group _______."',
    image: 'images/q1.jpg',
    choices: ['We are Ohio','Sigma edit with Subway Surfers gameplay','Eeffoc documentary in 144p','Roblox tycoon speedrun world record'],
    correct: 0
  },
  {
    id: 'q2',
    text: 'What is this?',
    image: 'images/q2.jpg',
    choices: ['HM Hammer','Emery Paper Plate','Bald SpongeBob PowerPoint','Fortnite Travis Scott (blurry edit)'],
    correct: 0
  },
  {
    id: 'q3',
    text: 'What is Michael Jordan about to do?',
    image: 'images/q3.jpg',
    choices: ['Say no','Hit the griddy','Drop a mixtape','Turn into a Sigma'],
    correct: 0
  },
  {
    id: 'q4',
    text: 'What is Speed like?',
    image: 'images/q4.jpg',
    choices: ['W','L','Subway Surfers gameplay on loop','Bald SpongeBob cameo arc'],
    correct: 0
  },
  {
    id: 'q5',
    text: 'What does "Eeffoc" mean in Brainrot canon?',
    image: 'images/q5.jpg',
    choices: ['Coffee spelled backwards','Adrian\'s secret Ohio base','Failed Roblox obby trailer','Minecraft villager Wi-Fi sound'],
    correct: 0
  },
  {
    id: 'q6',
    text: 'You see a paper plate with spaghetti glued on and googly eyes. What character is it?',
    image: 'images/q6.jpg',
    choices: ['Italian Brainrot','Sigma Shrek','Hamster Cult 2.0','Geometry Dash NPC'],
    correct: 0
  }
];

let cur = 0;
let score = 0;
const questionArea = document.getElementById('questionArea');
const qCounter = document.getElementById('qCounter');
const prevBtn = document.getElementById('prevBtn');
const nextBtn = document.getElementById('nextBtn');
const restartBtn = document.getElementById('restartBtn');

function renderQuestion(index){
  const q = questions[index];
  qCounter.textContent = `${index+1} / ${questions.length}`;
  questionArea.innerHTML = `
    <div class="question">
      <div class="q-img"><img src="${q.image}" alt="q-image" onerror="this.style.opacity=.12;this.previousSibling||null"></div>
      <div>
        <h3 style="margin:0 0 8px 0">${q.text}</h3>
        <div class="choices" id="choices"></div>
        <div class="meta"><small>Pick one. Correct answers are revealed after selection.</small></div>
      </div>
    </div>
  `;

  const choicesEl = document.getElementById('choices');
  choicesEl.innerHTML = '';
  q.choices.forEach((c, i) => {
    const btn = document.createElement('button');
    btn.className = 'choice';
    btn.innerHTML = `<strong>${String.fromCharCode(65+i)}.</strong> ${c}`;
    btn.addEventListener('click', () => chooseAnswer(index, i, btn));
    choicesEl.appendChild(btn);
  });

  // prev/next visibility
  prevBtn.style.display = index === 0 ? 'none' : 'inline-block';
  nextBtn.textContent = index === questions.length-1 ? 'Finish' : 'Next';
}

function chooseAnswer(qIndex, choiceIndex, btn){
  const q = questions[qIndex];
  const all = document.querySelectorAll('.choice');
  // prevent double answers
  if (all.some(x => x.classList.contains('correct') || x.classList.contains('wrong'))) return;

  if (choiceIndex === q.correct){
    btn.classList.add('correct');
    score++;
  } else {
    btn.classList.add('wrong');
    // reveal correct
    all[q.correct].classList.add('correct');
  }
}

prevBtn.addEventListener('click', ()=>{
  if (cur>0) { cur--; renderQuestion(cur); }
});

nextBtn.addEventListener('click', ()=>{
  if (cur < questions.length-1){ cur++; renderQuestion(cur); }
  else showResults();
});

restartBtn.addEventListener('click', ()=>{
  cur = 0; score = 0; restartBtn.classList.add('hidden'); renderQuestion(cur); nextBtn.classList.remove('hidden');
});

function showResults(){
  questionArea.innerHTML = `
    <div style="text-align:center;padding:28px">
      <h2>Results</h2>
      <p style="color:var(--muted)">You scored <strong>${score}</strong> out of <strong>${questions.length}</strong></p>
      <div style="display:flex;gap:8px;justify-content:center;margin-top:12px">
        <button id="retake">Retake</button>
        <button id="export">Export answers</button>
      </div>
    </div>
  `;
  nextBtn.classList.add('hidden');
  restartBtn.classList.remove('hidden');

  document.getElementById('retake').addEventListener('click', ()=>{ cur=0; score=0; restartBtn.classList.add('hidden'); nextBtn.classList.remove('hidden'); renderQuestion(cur); });
  document.getElementById('export').addEventListener('click', ()=>{
    const data = questions.map((q,i)=>({question:q.text, choices:q.choices, correct: String.fromCharCode(65+q.correct)}));
    const blob = new Blob([JSON.stringify(data, null, 2)], {type:'application/json'});
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a'); a.href = url; a.download = 'brainrot-answers.json'; a.click(); URL.revokeObjectURL(url);
  });
}

// initial render
renderQuestion(cur);
</script>
</body>
</html>
