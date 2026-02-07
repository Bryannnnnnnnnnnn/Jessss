<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>For You</title>
  <style>
    :root {
      --bg: #0f0f14;
      --card: #171725;
      --accent: #ff6b81;
      --text: #f5f5f7;
      --muted: #b9b9c2;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      min-height: 100vh;
      display: grid;
      place-items: center;
      background: radial-gradient(1200px 600px at 20% -10%, #1c1c2e, transparent),
                  radial-gradient(800px 400px at 120% 20%, #2a1830, transparent),
                  var(--bg);
      color: var(--text);
      font-family: system-ui, -apple-system, Segoe UI, Roboto, Inter, Arial, sans-serif;
    }
    .card {
      width: min(92vw, 520px);
      background: linear-gradient(180deg, rgba(255,255,255,.04), rgba(255,255,255,0)) , var(--card);
      border: 1px solid rgba(255,255,255,.08);
      border-radius: 20px;
      padding: 28px 26px 26px;
      box-shadow: 0 30px 80px rgba(0,0,0,.45);
      position: relative;
      overflow: hidden;
    }
    .glow {
      position: absolute; inset: -40% -20% auto auto; height: 240px; width: 240px;
      background: radial-gradient(circle at 30% 30%, rgba(255,107,129,.35), transparent 60%);
      filter: blur(20px);
      pointer-events: none;
    }
    h1 {
      font-size: 1.8rem; margin: 0 0 10px; letter-spacing: .3px;
    }
    p {
      color: var(--muted); line-height: 1.6; margin: 10px 0;
    }
    .name {
      color: var(--accent); font-weight: 700;
    }
    .btns {
      display: flex; gap: 12px; margin-top: 18px;
    }
    button {
      flex: 1; border-radius: 999px; border: 1px solid rgba(255,255,255,.12);
      background: #111121; color: var(--text); padding: 12px 14px;
      cursor: pointer; transition: transform .08s ease, background .2s ease, box-shadow .2s ease;
    }
    button.primary {
      background: linear-gradient(180deg, #ff7a8d, #ff5b73);
      color: #1a0c10; border: none; box-shadow: 0 10px 30px rgba(255,91,115,.35);
    }
    button:hover { transform: translateY(-1px); }
    .hidden { display: none; }
    .footer {
      text-align: center; margin-top: 16px; font-size: .85rem; color: #9aa0ff66;
    }
    .hearts { position: fixed; inset: 0; pointer-events: none; }
    .heart {
      position: absolute; color: #ff6b81; font-size: 14px; animation: float 3.5s linear forwards;
    }
    @keyframes float {
      from { transform: translateY(0) scale(1); opacity: 1; }
      to { transform: translateY(-120vh) scale(1.4); opacity: 0; }
    }
  </style>
</head>
<body>
  <div class="card">
    <div class="glow"></div>
    <h1>Hi <span class="name" id="toName">You</span>,</h1>
    <p id="msg">I’ve been meaning to tell you this for a while now, and instead of overthinking it any longer, I decided to be honest. I like you—more than a friend ever should. You might have already noticed, but I wanted to say it clearly and directly.</p>
    <p>I hesitated at first because I thought you might already have someone, but I realized that staying silent would only make me regret not trying. So here I am, taking my chance. Whatever your answer is—yes or no—I’m prepared to accept it. I’m not afraid of the outcome; I just didn’t want to hold back something real.</p>
    <p>We’ve known each other for a long time, and what made me like you isn’t just the obvious things. It’s not only because you’re beautiful, or because of your eyes or your smile—though all of that is true. It’s because of how you make me feel. With you, I feel calm. I feel safe. I don’t feel the need to pretend or be anyone else. When life feels heavy, you somehow show up and make things lighter without even trying.</p>
    <p>I know these feelings may sound one-sided, and that’s okay. I’m saying this because I value honesty, and because you matter enough to me to be truthful. I like you, and if you’re open to it, I’d genuinely like to court you and see where this could go.</p>
    <p>All I ask is that you’re completely honest with me in return. Don’t worry about sparing my feelings—I’ve already thought through every possible ending. No matter your answer, I’ll respect it, and I’ll be grateful that I had the courage to tell you how I feel.</p>

    <div class="btns" id="question">
      <button class="primary" onclick="answer(true)">I feel the same 💖</button>
      <button onclick="answer(false)">I need time 🤍</button>
    </div>

    <div class="hidden" id="yes">
      <p><strong>You just made my day.</strong> Thank you for trusting me with your heart.</p>
      <p>Let’s take this one step at a time, together. 🌙</p>
    </div>

    <div class="hidden" id="no">
      <p>Thank you for being honest. I respect that, truly.</p>
      <p>Whatever you decide, I’m grateful I got to tell you how I feel.</p>
    </div>

    <div class="footer">Made with honesty ✨</div>
  </div>

  <div class="hearts" id="hearts"></div>

  <script>
    // Customize here
    const recipientName = "Your Name"; // change this
    const customMessage = ""; // optional extra line

    document.getElementById('toName').textContent = recipientName;
    if (customMessage) {
      const p = document.createElement('p'); p.textContent = customMessage;
      document.querySelector('.card').insertBefore(p, document.getElementById('question'));
    }

    function answer(yes) {
      document.getElementById('question').classList.add('hidden');
      document.getElementById(yes ? 'yes' : 'no').classList.remove('hidden');
      if (yes) spawnHearts();
    }

    function spawnHearts() {
      const wrap = document.getElementById('hearts');
      for (let i = 0; i < 24; i++) {
        const h = document.createElement('div');
        h.className = 'heart'; h.textContent = '❤';
        h.style.left = Math.random() * 100 + 'vw';
        h.style.bottom = '-10px';
        h.style.animationDelay = Math.random() * .6 + 's';
        wrap.appendChild(h);
        setTimeout(() => h.remove(), 4000);
      }
    }
  </script>
</body>
</html>
