<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday My Love 🎂</title>
<link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@400;600;700&family=Playfair+Display:ital,wght@0,400;0,600;1,400&family=Nunito:wght@300;400;600&display=swap" rel="stylesheet">
<style>
  :root {
    --rose: #d42b4f;
    --blush: #ff8fab;
    --cream: #fff0f3;
    --gold: #ff4d6d;
    --deep: #3d0016;
    --soft: #ffe0e8;
    --lavender: #ffb3c1;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'Nunito', sans-serif;
    background: var(--deep);
    overflow: hidden;
    height: 100vh;
    width: 100vw;
    cursor: pointer;
  }

  #particles { position: fixed; inset: 0; pointer-events: none; z-index: 0; }
  .particle { position: absolute; border-radius: 50%; opacity: 0; animation: float linear infinite; }
  @keyframes float {
    0%   { transform: translateY(100vh) rotate(0deg); opacity: 0; }
    10%  { opacity: 1; }
    90%  { opacity: 1; }
    100% { transform: translateY(-10vh) rotate(720deg); opacity: 0; }
  }

  .screen {
    position: fixed; inset: 0; display: flex; flex-direction: column;
    align-items: center; justify-content: center; z-index: 10;
    opacity: 0; pointer-events: none; transition: opacity 0.8s ease;
  }
  .screen.active { opacity: 1; pointer-events: all; }

  #s0 { background: radial-gradient(ellipse at center, #7b0028 0%, #3d0016 60%, #1a000a 100%); }
  #s0 .big-heart {
    font-size: clamp(80px, 20vw, 160px);
    animation: heartbeat 1.4s ease-in-out infinite;
    filter: drop-shadow(0 0 30px #e8617a88);
    line-height: 1; margin-bottom: 20px;
  }
  @keyframes heartbeat {
    0%,100% { transform: scale(1); } 14% { transform: scale(1.15); }
    28% { transform: scale(1); } 42% { transform: scale(1.1); } 56% { transform: scale(1); }
  }
  #s0 h1 {
    font-family: 'Dancing Script', cursive;
    font-size: clamp(2rem, 7vw, 4.5rem);
    color: #ffffff; text-align: center; line-height: 1.3;
    text-shadow: 0 0 20px rgba(255,255,255,0.4); padding: 0 20px;
  }
  #s0 .tap-hint {
    margin-top: 30px; font-size: 0.95rem; color: #ffffff88;
    letter-spacing: 3px; text-transform: uppercase; animation: pulse 2s ease-in-out infinite;
  }
  @keyframes pulse { 0%,100%{opacity:0.4} 50%{opacity:1} }
  #s0 .stars { position: absolute; inset: 0; pointer-events: none; }
  .star { position: absolute; color: #fff; font-size: 10px; opacity: 0; animation: twinkle linear infinite; }
  @keyframes twinkle { 0%,100%{opacity:0;transform:scale(0.5)} 50%{opacity:1;transform:scale(1.2)} }

  #s1 { background: linear-gradient(135deg, #3d0016 0%, #6b0025 50%, #3d0016 100%); overflow: hidden; }
  #s1 .card {
    background: linear-gradient(145deg, rgba(255,255,255,0.07), rgba(255,255,255,0.02));
    border: 1px solid rgba(244,167,181,0.3); border-radius: 24px;
    padding: clamp(24px, 5vw, 50px); max-width: min(600px, 90vw);
    text-align: center; position: relative; backdrop-filter: blur(10px);
    box-shadow: 0 0 60px rgba(232,97,122,0.15), inset 0 0 40px rgba(255,255,255,0.03);
  }
  #s1 .card::before {
    content: ''; position: absolute; inset: -2px; border-radius: 26px;
    background: linear-gradient(45deg, #d42b4f, #ff8fab, #ff4d6d, #d42b4f);
    background-size: 300% 300%; z-index: -1; animation: borderGlow 4s linear infinite; opacity: 0.5;
  }
  @keyframes borderGlow { 0%{background-position:0% 50%} 50%{background-position:100% 50%} 100%{background-position:0% 50%} }
  #s1 .emoji-row { font-size: 2.5rem; margin-bottom: 14px; animation: bounce 0.6s ease infinite alternate; }
  @keyframes bounce { from{transform:translateY(0)} to{transform:translateY(-8px)} }
  #s1 .bday-title {
    font-family: 'Dancing Script', cursive; font-size: clamp(2rem, 7vw, 3.8rem);
    color: #ffffff; text-shadow: 0 0 20px rgba(255,255,255,0.3); margin-bottom: 16px;
  }

  .cute-illo {
    width: clamp(160px, 40vw, 220px); height: auto;
    margin: 0 auto 18px; display: block;
    filter: drop-shadow(0 6px 18px rgba(212,43,79,0.45));
    animation: floatIllo 3s ease-in-out infinite;
  }
  @keyframes floatIllo { 0%,100%{transform:translateY(0)} 50%{transform:translateY(-8px)} }

  #s1 .wish-text {
    font-family: 'Playfair Display', serif; font-style: italic; color: #ffffff;
    font-size: clamp(0.88rem, 2.4vw, 1.1rem); line-height: 1.8; margin-bottom: 20px;
  }
  #s1 .quote {
    font-family: 'Dancing Script', cursive; font-size: clamp(1rem, 3vw, 1.35rem);
    color: #ffffff; border-left: 3px solid var(--rose); padding-left: 16px;
    text-align: left; margin-bottom: 24px; line-height: 1.6;
  }
  .next-btn {
    background: linear-gradient(135deg, var(--rose), #c94b6a); color: white; border: none;
    border-radius: 50px; padding: 14px 36px; font-family: 'Nunito', sans-serif;
    font-size: 1rem; font-weight: 600; cursor: pointer; transition: all 0.3s ease;
    box-shadow: 0 8px 25px rgba(232,97,122,0.4); letter-spacing: 1px;
  }
  .next-btn:hover { transform: translateY(-3px); box-shadow: 0 12px 35px rgba(232,97,122,0.6); }
  .next-btn:active { transform: translateY(0); }

  #s2 { background: radial-gradient(ellipse at 30% 70%, #5c001f, #1a0009 60%); }
  #s2 .q-card {
    background: rgba(255,255,255,0.04); border: 1px solid rgba(244,167,181,0.25);
    border-radius: 28px; padding: clamp(28px, 6vw, 56px); max-width: min(520px, 90vw);
    text-align: center; backdrop-filter: blur(12px);
  }
  #s2 .q-emoji { font-size: 3.5rem; margin-bottom: 14px; }
  #s2 .q-title {
    font-family: 'Dancing Script', cursive; font-size: clamp(1.6rem, 5.5vw, 3rem);
    color: #ffffff; margin-bottom: 10px;
  }
  #s2 .q-sub { color: #ffffff88; font-size: 0.9rem; margin-bottom: 16px; font-style: italic; }

  .couple-illo {
    width: clamp(130px, 35vw, 180px); height: auto;
    margin: 0 auto 20px; display: block;
    filter: drop-shadow(0 4px 14px rgba(212,43,79,0.4));
    animation: floatIllo 3.5s ease-in-out infinite;
  }

  .btn-row { display: flex; gap: 20px; justify-content: center; flex-wrap: wrap; }
  #yes-btn {
    background: linear-gradient(135deg, #e8617a, #f5a0b0); color: white; border: none;
    border-radius: 50px; padding: 14px 40px; font-family: 'Dancing Script', cursive;
    font-size: 1.4rem; cursor: pointer; transition: all 0.3s;
    box-shadow: 0 8px 25px rgba(232,97,122,0.45);
  }
  #yes-btn:hover { transform: scale(1.1) rotate(-2deg); box-shadow: 0 12px 35px rgba(232,97,122,0.65); }
  #no-btn {
    background: transparent; color: #ffffff66; border: 2px solid #ffffff22;
    border-radius: 50px; padding: 14px 40px; font-family: 'Nunito', sans-serif;
    font-size: 1rem; cursor: pointer; transition: all 0.3s; position: relative;
  }
  #no-btn:hover { color: #ffffff33; }

  #reaction {
    position: fixed; inset: 0; background: rgba(35,0,12,0.95); z-index: 50;
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    opacity: 0; pointer-events: none; transition: opacity 0.5s;
  }
  #reaction.show { opacity: 1; pointer-events: all; }
  #reaction .r-text {
    font-family: 'Dancing Script', cursive; font-size: clamp(1.6rem, 6vw, 3.5rem);
    color: #ffffff; text-align: center; padding: 20px; animation: wobble 0.5s ease;
  }
  @keyframes wobble {
    0%{transform:rotate(-3deg) scale(0.8)} 50%{transform:rotate(3deg) scale(1.05)} 100%{transform:rotate(0deg) scale(1)}
  }
  #reaction .r-emoji { font-size: 5rem; margin-bottom: 20px; animation: spin 1s ease; }
  @keyframes spin { from{transform:rotate(-30deg) scale(0)} to{transform:rotate(0) scale(1)} }
  #reaction .r-btn {
    margin-top: 24px; background: linear-gradient(135deg, var(--rose), #c94b6a);
    color: white; border: none; border-radius: 50px; padding: 14px 36px;
    font-size: 1rem; cursor: pointer; font-family: 'Nunito', sans-serif; font-weight: 600;
  }

  #s3 { background: linear-gradient(160deg, #1a0009, #5c001f, #1a0009); overflow: hidden; padding: 20px; }
  #s3 .final-wrap { max-width: min(640px, 90vw); text-align: center; position: relative; z-index: 2; }

  .sticker-row {
    display: flex; gap: 14px; justify-content: center; margin-bottom: 24px; flex-wrap: wrap;
  }
  .sticker {
    width: clamp(70px, 18vw, 96px); height: clamp(70px, 18vw, 96px);
    border-radius: 20px; border: 2.5px solid rgba(212,43,79,0.6); overflow: hidden;
    box-shadow: 0 6px 20px rgba(232,97,122,0.3); transition: transform 0.3s; flex-shrink: 0;
    background: rgba(255,255,255,0.04); display: flex; align-items: center; justify-content: center;
  }
  .sticker:hover { transform: scale(1.1) rotate(3deg); }
  .sticker svg { width: 78%; height: 78%; }

  #s3 .f-title {
    font-family: 'Dancing Script', cursive; font-size: clamp(2rem, 7vw, 4rem);
    color: #ffffff; text-shadow: 0 0 25px rgba(255,255,255,0.25); margin-bottom: 6px;
  }
  #s3 .f-subtitle {
    font-family: 'Playfair Display', serif; font-style: italic; color: #ffffff;
    font-size: clamp(0.85rem, 2.5vw, 1.1rem); margin-bottom: 24px;
  }
  .msg-box {
    background: rgba(255,255,255,0.04); border: 1px solid rgba(244,167,181,0.2);
    border-radius: 20px; padding: 20px 24px; margin-bottom: 16px; text-align: left; position: relative;
  }
  .msg-box .m-icon { font-size: 1.4rem; margin-bottom: 8px; display: block; }
  .msg-box p {
    font-family: 'Playfair Display', serif; font-style: italic; color: #ffffff;
    font-size: clamp(0.85rem, 2.2vw, 1rem); line-height: 1.8;
  }
  #s3 .forever-tag {
    font-family: 'Dancing Script', cursive; font-size: clamp(1.4rem, 5vw, 2.5rem);
    color: #ffffff; margin-top: 20px; text-shadow: 0 0 15px rgba(255,255,255,0.3);
    animation: glow 2s ease-in-out infinite;
  }
  @keyframes glow {
    0%,100%{text-shadow:0 0 10px rgba(255,255,255,0.2)}
    50%{text-shadow:0 0 30px rgba(255,255,255,0.5),0 0 60px rgba(255,255,255,0.2)}
  }

  .confetti-piece {
    position: fixed; top: -20px; width: 10px; height: 10px; border-radius: 2px;
    animation: confettiFall linear forwards; z-index: 100; pointer-events: none;
  }
  @keyframes confettiFall { 0%{transform:translateY(0) rotate(0deg);opacity:1} 100%{transform:translateY(110vh) rotate(720deg);opacity:0} }

  .scroll-inner {
    max-height: 88vh; overflow-y: auto; width: 100%; scrollbar-width: none;
    display: flex; flex-direction: column; align-items: center; padding: 16px 10px;
  }
  .scroll-inner::-webkit-scrollbar { display: none; }

  .fade-up { opacity: 0; transform: translateY(30px); animation: fadeUp 0.7s ease forwards; }
  @keyframes fadeUp { to { opacity: 1; transform: translateY(0); } }

  .rose-bg { position: absolute; font-size: 1.5rem; opacity: 0.08; animation: floatRose linear infinite; pointer-events: none; }
  @keyframes floatRose { 0%{transform:translateY(100vh) rotate(0deg)} 100%{transform:translateY(-20vh) rotate(360deg)} }
</style>
</head>
<body>

<div id="particles"></div>

<!-- SCREEN 0 -->
<div class="screen active" id="s0">
  <div class="stars" id="stars"></div>
  <div class="big-heart">💖</div>
  <h1>I have a little<br>surprise for you…</h1>
  <p class="tap-hint">✨ tap anywhere to begin ✨</p>
</div>

<!-- SCREEN 1 -->
<div class="screen" id="s1">
  <div class="rose-bg" style="left:5%;animation-duration:12s;animation-delay:-3s">🌹</div>
  <div class="rose-bg" style="left:80%;animation-duration:9s;animation-delay:-6s">🌸</div>
  <div class="rose-bg" style="left:50%;animation-duration:14s;animation-delay:-1s">🌹</div>
  <div class="scroll-inner">
    <div class="card fade-up">
      <div class="emoji-row">🎂🎉🎁</div>
      <div class="bday-title">Happy Birthday My Love!</div>

      <svg class="cute-illo" viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg">
        <circle cx="100" cy="110" r="75" fill="#ff8fab" opacity="0.15"/>
        <ellipse cx="100" cy="162" rx="62" ry="10" fill="#c94b6a" opacity="0.4"/>
        <rect x="30" y="130" width="140" height="38" rx="10" fill="#ff6b8a"/>
        <rect x="30" y="130" width="140" height="12" rx="6" fill="#ff8fab"/>
        <rect x="48" y="98" width="104" height="36" rx="9" fill="#e8617a"/>
        <rect x="48" y="98" width="104" height="11" rx="5" fill="#ffb3c1"/>
        <rect x="66" y="72" width="68" height="30" rx="8" fill="#d42b4f"/>
        <rect x="66" y="72" width="68" height="10" rx="5" fill="#ff8fab"/>
        <ellipse cx="55" cy="132" rx="8" ry="5" fill="#ffe0e8"/>
        <ellipse cx="80" cy="133" rx="7" ry="4" fill="#ffe0e8"/>
        <ellipse cx="105" cy="132" rx="8" ry="5" fill="#ffe0e8"/>
        <ellipse cx="130" cy="133" rx="7" ry="4" fill="#ffe0e8"/>
        <ellipse cx="155" cy="132" rx="7" ry="4" fill="#ffe0e8"/>
        <text x="48" y="150" font-size="14" fill="#fff" opacity="0.9">♥</text>
        <text x="88" y="153" font-size="12" fill="#fff" opacity="0.8">♥</text>
        <text x="126" y="150" font-size="14" fill="#fff" opacity="0.9">♥</text>
        <text x="68" y="120" font-size="11" fill="#fff" opacity="0.85">♥</text>
        <text x="108" y="120" font-size="11" fill="#fff" opacity="0.85">♥</text>
        <rect x="83" y="52" width="8" height="22" rx="4" fill="#ffb3c1"/>
        <rect x="100" y="48" width="8" height="26" rx="4" fill="#ff8fab"/>
        <rect x="117" y="52" width="8" height="22" rx="4" fill="#ffb3c1"/>
        <ellipse cx="87" cy="50" rx="5" ry="7" fill="#f5c842" opacity="0.9"/>
        <ellipse cx="87" cy="49" rx="3" ry="5" fill="#fff" opacity="0.6"/>
        <ellipse cx="104" cy="45" rx="5" ry="7" fill="#f5c842" opacity="0.9"/>
        <ellipse cx="104" cy="44" rx="3" ry="5" fill="#fff" opacity="0.6"/>
        <ellipse cx="121" cy="50" rx="5" ry="7" fill="#f5c842" opacity="0.9"/>
        <ellipse cx="121" cy="49" rx="3" ry="5" fill="#fff" opacity="0.6"/>
        <text x="22" y="60" font-size="16" fill="#f5c842" opacity="0.8">✦</text>
        <text x="162" y="70" font-size="14" fill="#ff8fab" opacity="0.8">✦</text>
        <text x="150" y="42" font-size="10" fill="#fff" opacity="0.6">✧</text>
        <text x="32" y="90" font-size="10" fill="#fff" opacity="0.5">✧</text>
      </svg>

      <p class="wish-text">
        On this special day, the universe is celebrating <em>you</em> —
        because someone as wonderful as you deserves every bit of joy the world can give.
        I hope this birthday wraps you in warmth, laughter, and all the love you deserve. 🌟
      </p>
      <div class="quote">
        "I don't know when I touch your hands… you become my best forever.
        You've given me so much happiness in my happiness,
        and you are the best choice I have ever chosen."
      </div>
      <button class="next-btn" onclick="goTo(2)">Next Surprise 🎀</button>
    </div>
  </div>
</div>

<!-- SCREEN 2 -->
<div class="screen" id="s2">
  <div class="q-card fade-up">
    <div class="q-emoji">🥺💍</div>

    <svg class="couple-illo" viewBox="0 0 200 160" xmlns="http://www.w3.org/2000/svg">
      <ellipse cx="100" cy="140" rx="70" ry="12" fill="#ff8fab" opacity="0.18"/>
      <ellipse cx="68" cy="95" rx="22" ry="30" fill="#ff8fab"/>
      <path d="M46,100 Q68,118 90,100" fill="#d42b4f" opacity="0.5"/>
      <circle cx="68" cy="58" r="22" fill="#ffcba4"/>
      <ellipse cx="68" cy="45" rx="22" ry="12" fill="#4a2010"/>
      <ellipse cx="52" cy="62" rx="8" ry="16" fill="#4a2010"/>
      <ellipse cx="84" cy="62" rx="8" ry="16" fill="#4a2010"/>
      <circle cx="61" cy="58" r="3.5" fill="#2d1b0e"/>
      <circle cx="75" cy="58" r="3.5" fill="#2d1b0e"/>
      <circle cx="62" cy="57" r="1.2" fill="#fff"/>
      <circle cx="76" cy="57" r="1.2" fill="#fff"/>
      <ellipse cx="57" cy="64" rx="5" ry="3" fill="#ff8fab" opacity="0.6"/>
      <ellipse cx="79" cy="64" rx="5" ry="3" fill="#ff8fab" opacity="0.6"/>
      <path d="M62,67 Q68,73 74,67" stroke="#c94b6a" stroke-width="2" fill="none" stroke-linecap="round"/>
      <path d="M90,88 Q105,95 108,102" stroke="#ffcba4" stroke-width="7" fill="none" stroke-linecap="round"/>
      <rect x="110" y="68" width="44" height="60" rx="14" fill="#5b8dd9"/>
      <circle cx="132" cy="52" r="22" fill="#ffcba4"/>
      <ellipse cx="132" cy="38" rx="20" ry="10" fill="#2d1505"/>
      <circle cx="125" cy="52" r="3.5" fill="#2d1b0e"/>
      <circle cx="139" cy="52" r="3.5" fill="#2d1b0e"/>
      <circle cx="126" cy="51" r="1.2" fill="#fff"/>
      <circle cx="140" cy="51" r="1.2" fill="#fff"/>
      <ellipse cx="120" cy="58" rx="5" ry="3" fill="#ff8fab" opacity="0.5"/>
      <ellipse cx="144" cy="58" rx="5" ry="3" fill="#ff8fab" opacity="0.5"/>
      <path d="M126,61 Q132,67 138,61" stroke="#c94b6a" stroke-width="2" fill="none" stroke-linecap="round"/>
      <path d="M110,88 Q105,95 108,102" stroke="#ffcba4" stroke-width="7" fill="none" stroke-linecap="round"/>
      <ellipse cx="108" cy="104" rx="9" ry="6" fill="#ffcba4"/>
      <text x="88" y="30" font-size="22" fill="#d42b4f">💖</text>
      <text x="30" y="40" font-size="12" fill="#f5c842" opacity="0.8">✦</text>
      <text x="162" y="35" font-size="10" fill="#ff8fab" opacity="0.9">✦</text>
      <text x="20" y="100" font-size="9" fill="#fff" opacity="0.5">✧</text>
      <text x="170" y="95" font-size="9" fill="#fff" opacity="0.5">✧</text>
    </svg>

    <div class="q-title">Can I be your<br>permanent girlfriend?</div>
    <p class="q-sub">Choose wisely… my heart is waiting 💓</p>
    <div class="btn-row">
      <button id="yes-btn" onclick="showYesReaction()">Yes! 💖</button>
      <button id="no-btn" onmouseover="runAwayNo(this)" onclick="showNoReaction()">No 🙈</button>
    </div>
  </div>
</div>

<!-- REACTION OVERLAY -->
<div id="reaction">
  <div class="r-emoji" id="r-emoji">🎉</div>
  <div class="r-text" id="r-text">YAY!</div>
  <button class="r-btn" onclick="document.getElementById('reaction').classList.remove('show'); setTimeout(()=>goTo(3),400)">See the last surprise 💌</button>
</div>

<!-- SCREEN 3 -->
<div class="screen" id="s3">
  <div class="scroll-inner">
    <div class="final-wrap fade-up">

      <div class="sticker-row">
        <div class="sticker">
          <svg viewBox="0 0 80 80" xmlns="http://www.w3.org/2000/svg">
            <circle cx="40" cy="40" r="36" fill="#ff8fab" opacity="0.2"/>
            <path d="M40,58 C40,58 18,44 18,30 C18,22 24,16 32,18 C36,19 40,23 40,23 C40,23 44,19 48,18 C56,16 62,22 62,30 C62,44 40,58 40,58Z" fill="#d42b4f"/>
            <path d="M32,26 C29,26 27,29 27,32" stroke="#fff" stroke-width="2.5" fill="none" stroke-linecap="round" opacity="0.6"/>
            <text x="28" y="75" font-size="9" fill="#ffffff99" font-family="sans-serif">love</text>
          </svg>
        </div>
        <div class="sticker">
          <svg viewBox="0 0 80 80" xmlns="http://www.w3.org/2000/svg">
            <circle cx="40" cy="40" r="36" fill="#ffb3c1" opacity="0.2"/>
            <circle cx="24" cy="24" r="9" fill="#c9856a"/>
            <circle cx="56" cy="24" r="9" fill="#c9856a"/>
            <circle cx="24" cy="24" r="5" fill="#e8a89a"/>
            <circle cx="56" cy="24" r="5" fill="#e8a89a"/>
            <circle cx="40" cy="38" r="22" fill="#d4956e"/>
            <ellipse cx="40" cy="46" rx="10" ry="7" fill="#c9856a"/>
            <ellipse cx="40" cy="42" rx="4" ry="3" fill="#5a2d10"/>
            <circle cx="32" cy="34" r="3.5" fill="#2d1505"/>
            <circle cx="48" cy="34" r="3.5" fill="#2d1505"/>
            <circle cx="33" cy="33" r="1.2" fill="#fff"/>
            <circle cx="49" cy="33" r="1.2" fill="#fff"/>
            <ellipse cx="27" cy="40" rx="5" ry="3" fill="#ff8fab" opacity="0.6"/>
            <ellipse cx="53" cy="40" rx="5" ry="3" fill="#ff8fab" opacity="0.6"/>
            <path d="M34,49 Q40,54 46,49" stroke="#5a2d10" stroke-width="1.8" fill="none" stroke-linecap="round"/>
            <text x="32" y="24" font-size="14" fill="#d42b4f">♥</text>
          </svg>
        </div>
        <div class="sticker">
          <svg viewBox="0 0 80 80" xmlns="http://www.w3.org/2000/svg">
            <circle cx="40" cy="40" r="36" fill="#ff6b8a" opacity="0.15"/>
            <rect x="14" y="26" width="52" height="36" rx="6" fill="#ff8fab"/>
            <path d="M14,26 L40,48 L66,26 Z" fill="#d42b4f"/>
            <path d="M14,62 L32,45" stroke="#c94b6a" stroke-width="1.5" fill="none"/>
            <path d="M66,62 L48,45" stroke="#c94b6a" stroke-width="1.5" fill="none"/>
            <path d="M40,38 C40,38 34,32 34,28 C34,25 36,23 38,24 C39,24.5 40,26 40,26 C40,26 41,24.5 42,24 C44,23 46,25 46,28 C46,32 40,38 40,38Z" fill="#fff"/>
            <text x="16" y="24" font-size="10" fill="#f5c842">✦</text>
            <text x="56" y="22" font-size="9" fill="#fff" opacity="0.8">✧</text>
          </svg>
        </div>
        <div class="sticker">
          <svg viewBox="0 0 80 80" xmlns="http://www.w3.org/2000/svg">
            <circle cx="40" cy="40" r="36" fill="#7b0028" opacity="0.3"/>
            <circle cx="38" cy="40" r="20" fill="#f5c842"/>
            <circle cx="46" cy="34" r="16" fill="#3d0016"/>
            <circle cx="28" cy="38" r="2.5" fill="#2d1505"/>
            <circle cx="36" cy="34" r="2.5" fill="#2d1505"/>
            <path d="M26,43 Q30,47 36,44" stroke="#5a2d10" stroke-width="1.8" fill="none" stroke-linecap="round"/>
            <ellipse cx="23" cy="42" rx="4" ry="2.5" fill="#ff8fab" opacity="0.5"/>
            <text x="52" y="30" font-size="14" fill="#f5c842">✦</text>
            <text x="58" y="52" font-size="10" fill="#fff" opacity="0.8">✧</text>
            <text x="14" y="22" font-size="10" fill="#f5c842" opacity="0.8">✦</text>
          </svg>
        </div>
      </div>

      <div class="f-title">I Will Always Be There For You 💗</div>
      <div class="f-subtitle">Now & forever, through every storm and sunshine</div>
      <div class="msg-box">
        <span class="m-icon">🌸</span>
        <p>I am happy to have you in my life. You are my best forever —
        someone I never want to lose. Every moment with you feels like a blessing I never knew I needed.</p>
      </div>
      <div class="msg-box">
        <span class="m-icon">☀️</span>
        <p>You have given me so much happiness in my happiness.
        You are truly the best choice I have ever chosen, and I would choose you again a million times over.</p>
      </div>
      <div class="msg-box">
        <span class="m-icon">🤝</span>
        <p>Don't worry about your hard times — <strong style="color:#ff8fab">I am there for you, always and forever.</strong>
        When the world feels heavy, remember you have me standing right beside you, holding your hand and never letting go.</p>
      </div>
      <div class="msg-box">
        <span class="m-icon">💫</span>
        <p>I don't know when I touch your hands… something magical happens inside me.
        You are my peace, my joy, my home. Happy Birthday, my love — may every day feel as special as you make me feel.</p>
      </div>
      <div class="forever-tag">— Always yours, forever & ever 💖 —</div>
    </div>
  </div>
</div>

<script>
  (function spawnStars() {
    const c = document.getElementById('stars');
    for (let i = 0; i < 60; i++) {
      const s = document.createElement('div');
      s.className = 'star';
      s.textContent = ['✦','✧','⋆','·','★'][Math.floor(Math.random()*5)];
      s.style.left = Math.random()*100+'%';
      s.style.top  = Math.random()*100+'%';
      s.style.animationDuration = (2+Math.random()*4)+'s';
      s.style.animationDelay   = (Math.random()*5)+'s';
      s.style.fontSize = (8+Math.random()*14)+'px';
      c.appendChild(s);
    }
  })();

  (function spawnParticles() {
    const colors = ['#d42b4f','#ff8fab','#ff4d6d','#ffb3c1','#ffe0e8'];
    const emojis = ['💖','🌸','✨','🌹','💫','🎀'];
    const c = document.getElementById('particles');
    for (let i = 0; i < 18; i++) {
      const p = document.createElement('div');
      if (Math.random() > 0.5) {
        p.className = 'particle';
        p.style.background = colors[Math.floor(Math.random()*colors.length)];
        p.style.width = p.style.height = (4+Math.random()*8)+'px';
      } else {
        p.style.position = 'absolute';
        p.style.fontSize = (10+Math.random()*12)+'px';
        p.textContent = emojis[Math.floor(Math.random()*emojis.length)];
        p.style.animation = `float ${8+Math.random()*10}s linear infinite`;
      }
      p.style.left = Math.random()*100+'%';
      p.style.animationDuration = (8+Math.random()*12)+'s';
      p.style.animationDelay   = (-Math.random()*12)+'s';
      c.appendChild(p);
    }
  })();

  let current = 0;
  function goTo(n) {
    document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
    document.getElementById('s'+n).classList.add('active');
    current = n;
    if (n === 3) launchConfetti();
  }

  document.getElementById('s0').addEventListener('click', () => goTo(1));

  let noClicks = 0;
  function runAwayNo(btn) {
    const margin = 80;
    const maxX = window.innerWidth  - btn.offsetWidth  - margin;
    const maxY = window.innerHeight - btn.offsetHeight - margin;
    btn.style.position = 'fixed';
    btn.style.left = (margin + Math.random() * maxX) + 'px';
    btn.style.top  = (margin + Math.random() * maxY) + 'px';
    btn.style.zIndex = 999;
    btn.style.transition = 'all 0.3s ease';
  }

  function showNoReaction() {
    noClicks++;
    const reactions = [
      { emoji:'😭', text:'Noooo!! Please say yes… 🥺' },
      { emoji:'🙈', text:'Okay fine… but my heart is broken 💔' },
      { emoji:'😤', text:'I am not accepting no as an answer! 😤' },
    ];
    const r = reactions[Math.min(noClicks-1, reactions.length-1)];
    document.getElementById('r-emoji').textContent = r.emoji;
    document.getElementById('r-text').textContent  = r.text;
    document.getElementById('reaction').classList.add('show');
    setTimeout(() => document.getElementById('reaction').classList.remove('show'), 2000);
  }

  function showYesReaction() {
    document.getElementById('r-emoji').textContent = '🥳💖';
    document.getElementById('r-text').textContent  = 'YESSSS!! You made me the happiest! 💗';
    document.getElementById('reaction').classList.add('show');
    launchConfetti();
  }

  function launchConfetti() {
    const colors = ['#d42b4f','#ff8fab','#ff4d6d','#ffb3c1','#ffffff','#ffe0e8'];
    for (let i = 0; i < 80; i++) {
      setTimeout(() => {
        const c = document.createElement('div');
        c.className = 'confetti-piece';
        c.style.left = Math.random()*100+'vw';
        c.style.background = colors[Math.floor(Math.random()*colors.length)];
        c.style.width  = (6+Math.random()*8)+'px';
        c.style.height = (6+Math.random()*8)+'px';
        c.style.borderRadius = Math.random()>0.5 ? '50%' : '2px';
        c.style.animationDuration = (2+Math.random()*3)+'s';
        c.style.animationDelay = '0s';
        document.body.appendChild(c);
        setTimeout(() => c.remove(), 5000);
      }, i*35);
    }
  }
</script>
</body>
</html> 
