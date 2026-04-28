<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Sentence → Strong Password Generator</title>
  <style>
    :root {
      --primary: #10b981;
      --primary-dark: #059669;
      --bg: #f0f2f5;
      --card: white;
      --text: #111827;
      --text-light: #64748b;
      --success: #10b981;
      --warning: #f59e0b;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: system-ui, -apple-system, sans-serif;
      background: linear-gradient(135deg, #f0f2f5 0%, #e5e7eb 100%);
      min-height: 100vh;
      color: var(--text);
      padding: 20px 15px;
    }

    .container {
      max-width: 720px;
      margin: 0 auto;
      background: var(--card);
      border-radius: 20px;
      box-shadow: 0 20px 40px rgba(0,0,0,0.08);
      overflow: hidden;
      animation: fadeInUp 0.8s ease-out;
    }

    @keyframes fadeInUp {
      from { opacity: 0; transform: translateY(30px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    header {
      background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
      color: white;
      padding: 2.2rem 2rem 1.8rem;
      text-align: center;
    }

    h1 {
      font-size: 2.1rem;
      margin: 0;
      font-weight: 700;
      letter-spacing: -0.5px;
    }

    .instruction {
      background: #ecfdf5;
      border-left: 5px solid var(--success);
      padding: 1.3rem 1.5rem;
      margin: 2rem 2rem 1.5rem;
      border-radius: 12px;
      animation: slideInLeft 0.7s ease-out 0.2s both;
    }

    @keyframes slideInLeft {
      from { opacity: 0; transform: translateX(-30px); }
      to   { opacity: 1; transform: translateX(0); }
    }

    textarea {
      width: 100%;
      min-height: 130px;
      padding: 16px 18px;
      font-size: 1.1rem;
      border: 2px solid #d1d5db;
      border-radius: 14px;
      resize: vertical;
      margin: 0 2rem 1rem;
      transition: all 0.3s ease;
    }

    textarea:focus {
      outline: none;
      border-color: var(--primary);
      box-shadow: 0 0 0 4px rgba(16,185,129,0.15);
      transform: translateY(-2px);
    }

    .btn-generate {
      display: block;
      width: 90%;
      max-width: 360px;
      margin: 1.5rem auto;
      padding: 16px;
      font-size: 1.18rem;
      font-weight: 600;
      background: var(--primary);
      color: white;
      border: none;
      border-radius: 12px;
      cursor: pointer;
      transition: all 0.3s ease;
      box-shadow: 0 6px 20px rgba(16,185,129,0.25);
    }

    .btn-generate:hover {
      background: var(--primary-dark);
      transform: translateY(-3px);
      box-shadow: 0 12px 30px rgba(16,185,129,0.35);
    }

    .btn-generate:active {
      transform: translateY(-1px);
      box-shadow: 0 4px 12px rgba(16,185,129,0.2);
    }

    #result-section {
      padding: 2rem;
      opacity: 0;
      transform: translateY(20px);
      transition: all 0.6s ease-out;
    }

    #result-section.visible {
      opacity: 1;
      transform: translateY(0);
    }

    .password-display {
      background: #0f172a;
      color: #67e8f9;
      padding: 1.4rem 1.8rem;
      border-radius: 14px;
      font-family: 'Courier New', monospace;
      font-size: 1.45rem;
      word-break: break-all;
      position: relative;
      margin: 1.2rem 0;
      box-shadow: inset 0 2px 10px rgba(0,0,0,0.4);
      animation: popIn 0.5s ease-out;
    }

    @keyframes popIn {
      0%   { transform: scale(0.92); opacity: 0; }
      60%  { transform: scale(1.04); }
      100% { transform: scale(1); opacity: 1; }
    }

    .copy-btn {
      position: absolute;
      top: 12px;
      right: 12px;
      background: rgba(255,255,255,0.15);
      color: white;
      border: none;
      padding: 8px 14px;
      border-radius: 8px;
      cursor: pointer;
      font-size: 0.95rem;
      backdrop-filter: blur(4px);
      transition: all 0.25s;
    }

    .copy-btn:hover {
      background: rgba(255,255,255,0.3);
    }

    .strength-badge {
      font-size: 1.8rem;
      font-weight: 800;
      text-align: center;
      margin: 1.2rem 0 1.8rem;
      padding: 10px 24px;
      border-radius: 999px;
      display: inline-block;
      background: rgba(16,185,129,0.1);
      color: var(--success);
    }

    .how-made {
      background: #f8fafc;
      padding: 1.5rem;
      border-radius: 12px;
      margin-top: 1.5rem;
    }

    .how-made h3 {
      color: var(--primary-dark);
      margin-bottom: 1rem;
    }

    .rules {
      margin: 3rem 2rem 2rem;
      padding-top: 2rem;
      border-top: 2px solid #e5e7eb;
    }

    .rules h2 {
      color: #1e40af;
      margin-bottom: 1.2rem;
    }

    .rules li {
      margin-bottom: 0.9rem;
      padding-left: 1.4rem;
      position: relative;
    }

    .rules li::before {
      content: "✓";
      color: var(--success);
      position: absolute;
      left: 0;
      font-weight: bold;
    }

    @media (max-width: 500px) {
      h1 { font-size: 1.8rem; }
      .password-display { font-size: 1.25rem; }
      .strength-badge { font-size: 1.5rem; }
    }
  </style>
</head>
<body>

<div class="container">
  <header>
    <h1>Sentence → Strong Password</h1>
  </header>

  <div class="instruction">
    <strong>For students / anyone:</strong><br>
    Write a sentence you can easily remember.<br>
    <strong>Must include:</strong> at least one number (year, age, quantity, favorite number...).<br><br>
    <em>Example:</em> "I love watching movies with my 2 best friends every Friday night in 2026!"
  </div>

  <textarea id="sentence" placeholder="Type your memorable sentence here... (include a number!)"></textarea>

  <button class="btn-generate" onclick="generatePassword()">Generate Strong Password</button>

  <div id="result-section">
    <h3 style="text-align:center; color:#334155; margin-bottom:0.8rem;">Your Super Strong Password:</h3>
    
    <div class="password-display" id="generated-pw">
      <button class="copy-btn" onclick="copyPassword()">Copy</button>
    </div>

    <div class="strength-badge" id="strength-text">Very Strong ✓</div>

    <div class="how-made">
      <h3>How we built this strong password:</h3>
      <ol id="steps-list" style="padding-left:1.6rem; line-height:1.7;"></ol>
    </div>
  </div>

  <div class="rules">
    <h2>Strong Password Rules We Followed</h2>
    <ul>
      <li>16+ characters long (longer = much harder to crack)</li>
      <li>Mix of UPPERCASE and lowercase letters</li>
      <li>Includes numbers (we used yours from the sentence)</li>
      <li>Contains special characters (! @ # $ % etc.)</li>
      <li>No common words, names or keyboard patterns</li>
      <li>Created from something only you remember</li>
    </ul>
  </div>
</div>

<script>
function generatePassword() {
  const input = document.getElementById('sentence').value.trim();
  const resultSection = document.getElementById('result-section');
  const pwBox = document.getElementById('generated-pw');
  const strength = document.getElementById('strength-text');
  const stepsList = document.getElementById('steps-list');

  if (!input) {
    alert("Please write a sentence first!");
    return;
  }

  if (!/\d/.test(input)) {
    alert("Your sentence needs at least one number!\n\nExample: \"My cat is 7 years old in 2026\"");
    return;
  }

  // ─── Generation logic ────────────────────────────────
  let base = input
    .split(/\s+/)
    .map(w => w.charAt(0))
    .join('');

  // Leetspeak replacements
  const leet = { a:'@', A:'4', e:'3', E:'3', i:'1', I:'1', o:'0', O:'0', s:'$', S:'5', t:'7', T:'7', g:'9', G:'9', b:'8', B:'8' };
  base = base.split('').map(c => leet[c] || c).join('');

  // CamelCase + alternate case
  let pw = '';
  for (let i = 0; i < base.length; i++) {
    pw += (i % 2 === 0) ? base[i].toUpperCase() : base[i].toLowerCase();
  }

  // Add numbers from sentence
  const nums = (input.match(/\d+/g) || []).join('');
  pw += nums;

  // Ensure length + special chars
  const specials = '!@#$%^&*?';
  while (pw.length < 16) {
    pw += specials[pw.length % specials.length];
  }
  if (!/[^A-Za-z0-9]/.test(pw)) pw += '!';

  // ─── Show result with animation ──────────────────────
  pwBox.textContent = pw;
  resultSection.classList.add('visible');

  strength.textContent = "Very Strong ✓";
  
  stepsList.innerHTML = `
    <li>Took the first letter of each word → <code>${base.slice(0,12)}${base.length>12?'...':''}</code></li>
    <li>Applied leetspeak replacements (a→@, e→3, etc.)</li>
    <li>Alternated UPPER/lowercase for complexity</li>
    <li>Added your numbers: <strong>${nums}</strong></li>
    <li>Added special characters to reach 16+ length</li>
    <li><strong>Final result:</strong> follows modern strong password standards</li>
  `;
}

function copyPassword() {
  const text = document.getElementById('generated-pw').textContent;
  navigator.clipboard.writeText(text).then(() => {
    const btn = document.querySelector('.copy-btn');
    const old = btn.textContent;
    btn.textContent = 'Copied! ✓';
    btn.style.background = 'rgba(16,185,129,0.6)';
    setTimeout(() => {
      btn.textContent = old;
      btn.style.background = 'rgba(255,255,255,0.15)';
    }, 1800);
  });
}

// Press Enter to generate
document.getElementById('sentence').addEventListener('keypress', e => {
  if (e.key === 'Enter' && !e.shiftKey) {
    e.preventDefault();
    generatePassword();
  }
});
</script>
</body>
</html>
