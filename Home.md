``Welcome to the Ai-smart-tutor- wiki!
<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8"/>
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>AI Smart Tutor — Free Question Solver | Hindi & English</title>
  <meta name="description" content="Free AI-powered question solver for students. Get step-by-step answers in Hindi and English for Maths, Physics, Chemistry, Biology and more."/>
  <meta name="keywords" content="AI tutor, question solver, Hindi tutor, maths solver, physics help, free education, student helper"/>

  <!-- ╔══════════════════════════════════════════════════════╗
       ║  STEP 1: Replace ca-pub-XXXXXXXXXXXXXXXX            ║
       ║  with YOUR Google AdSense Publisher ID everywhere   ║
       ║  STEP 2: Replace each data-ad-slot number           ║
       ║  with your actual Ad Slot IDs from AdSense          ║
       ╚══════════════════════════════════════════════════════╝ -->
  <script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXXXXXXXXXX"
     crossorigin="anonymous"></script>

  <script src="https://js.puter.com/v2/"></script>
  <script src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js" async></script>

  <style>
    *,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
    :root{
      --bg:#0f1117;--surface:#1a1d27;--surface2:#222535;--border:#2e3148;
      --accent:#6c63ff;--accent2:#a78bfa;--green:#22c55e;
      --text:#e2e8f0;--muted:#8892a4;--radius:14px;--shadow:0 4px 24px rgba(0,0,0,.45)
    }
    body{font-family:'Segoe UI',system-ui,sans-serif;background:var(--bg);color:var(--text);min-height:100vh;display:flex;flex-direction:column}

    /* AD BLOCKS */
    .ad-wrap{background:var(--surface);border:1px solid var(--border);border-radius:10px;padding:8px;text-align:center;display:flex;flex-direction:column;align-items:center;justify-content:center}
    .ad-label{font-size:.58rem;color:var(--muted);text-transform:uppercase;letter-spacing:.06em;margin-bottom:4px}
    .ad-top{border-radius:0;border-left:none;border-right:none;border-top:none;min-height:100px;padding:10px 16px}
    .ad-infeed{min-height:100px}
    .ad-inarticle{min-height:90px}

    /* HEADER */
    header{background:linear-gradient(135deg,#1e1b4b 0%,#312e81 50%,#1e1b4b 100%);padding:14px 20px;display:flex;align-items:center;gap:12px;border-bottom:1px solid var(--border);position:sticky;top:0;z-index:100}
    .logo{width:42px;height:42px;background:linear-gradient(135deg,var(--accent),var(--accent2));border-radius:11px;display:grid;place-items:center;font-size:20px;flex-shrink:0}
    .header-text h1{font-size:1.15rem;font-weight:700;background:linear-gradient(90deg,#c4b5fd,#818cf8);-webkit-background-clip:text;-webkit-text-fill-color:transparent}
    .header-text p{font-size:.72rem;color:var(--muted);margin-top:1px}
    .model-badge{margin-left:auto;background:rgba(108,99,255,.15);border:1px solid rgba(108,99,255,.35);color:var(--accent2);padding:4px 11px;border-radius:20px;font-size:.68rem;font-weight:600;white-space:nowrap}

    /* LAYOUT */
    .app-wrapper{display:flex;flex:1;max-width:1360px;width:100%;margin:0 auto;padding:18px 14px;gap:0}

    /* LEFT SIDEBAR */
    .sidebar-left{width:195px;flex-shrink:0;margin-right:16px;display:flex;flex-direction:column;gap:0}
    .sidebar-title{font-size:.65rem;font-weight:700;letter-spacing:.08em;color:var(--muted);text-transform:uppercase;margin-bottom:8px;padding-left:4px}
    .subject-btn{display:flex;align-items:center;gap:9px;width:100%;padding:8px 10px;background:transparent;border:1px solid transparent;border-radius:9px;cursor:pointer;color:var(--muted);font-size:.82rem;transition:all .2s;margin-bottom:2px;text-align:left}
    .subject-btn:hover{background:var(--surface2);color:var(--text)}
    .subject-btn.active{background:rgba(108,99,255,.15);border-color:rgba(108,99,255,.35);color:var(--accent2)}
    .subject-btn .icon{font-size:.92rem;width:18px;text-align:center}
    .sidebar-divider{border:none;border-top:1px solid var(--border);margin:10px 0}
    .history-list{display:flex;flex-direction:column;gap:2px}
    .history-item{padding:6px 9px;border-radius:7px;font-size:.72rem;color:var(--muted);cursor:pointer;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;transition:background .2s}
    .history-item:hover{background:var(--surface2);color:var(--text)}
    .ad-sidebar-box{margin-top:14px}

    /* MAIN */
    .main{flex:1;display:flex;flex-direction:column;gap:12px;min-width:0}

    /* PILLS */
    .subject-pills{display:none;gap:7px;flex-wrap:wrap}
    .pill{padding:5px 11px;border-radius:20px;background:var(--surface2);border:1px solid var(--border);color:var(--muted);font-size:.75rem;cursor:pointer;transition:all .2s;white-space:nowrap}
    .pill.active,.pill:hover{background:rgba(108,99,255,.2);border-color:var(--accent);color:var(--accent2)}

    /* INPUT CARD */
    .input-card{background:var(--surface);border:1px solid var(--border);border-radius:var(--radius);padding:16px;box-shadow:var(--shadow)}
    .input-label{font-size:.73rem;color:var(--muted);margin-bottom:7px;display:flex;align-items:center;gap:5px}
    textarea{width:100%;min-height:95px;background:var(--surface2);border:1px solid var(--border);border-radius:9px;color:var(--text);font-size:.9rem;padding:10px 12px;resize:vertical;outline:none;font-family:inherit;line-height:1.6;transition:border-color .2s}
    textarea:focus{border-color:var(--accent)}
    textarea::placeholder{color:var(--muted)}
    .upload-strip{display:flex;align-items:center;gap:9px;margin-top:9px;flex-wrap:wrap}
    .upload-btn{display:flex;align-items:center;gap:5px;padding:6px 12px;border-radius:7px;background:var(--surface2);border:1px dashed var(--border);color:var(--muted);font-size:.75rem;cursor:pointer;transition:all .2s}
    .upload-btn:hover{border-color:var(--accent);color:var(--accent2)}
    #fileInput{display:none}
    #imagePreview{width:42px;height:42px;object-fit:cover;border-radius:7px;border:1px solid var(--border);display:none}
    .remove-img{background:none;border:none;color:var(--muted);cursor:pointer;font-size:.95rem;display:none}
    .remove-img:hover{color:#f87171}
    .action-row{display:flex;align-items:center;gap:8px;margin-top:10px;flex-wrap:wrap}
    .lang-select{background:var(--surface2);border:1px solid var(--border);color:var(--text);border-radius:7px;padding:7px 10px;font-size:.78rem;cursor:pointer;outline:none;flex-shrink:0}
    .solve-btn{display:flex;align-items:center;gap:7px;padding:9px 20px;border-radius:9px;background:linear-gradient(135deg,var(--accent),#818cf8);border:none;color:#fff;font-size:.85rem;font-weight:600;cursor:pointer;transition:opacity .2s,transform .1s;white-space:nowrap}
    .solve-btn:hover{opacity:.9}.solve-btn:active{transform:scale(.97)}.solve-btn:disabled{opacity:.5;cursor:not-allowed}
    .clear-btn{margin-left:auto;background:transparent;border:1px solid var(--border);color:var(--muted);border-radius:7px;padding:7px 12px;font-size:.75rem;cursor:pointer;transition:all .2s}
    .clear-btn:hover{border-color:#f87171;color:#f87171}

    /* LOADER */
    .loader{display:none;align-items:center;gap:11px;padding:13px 16px;background:var(--surface);border:1px solid var(--border);border-radius:var(--radius)}
    .loader.visible{display:flex}
    .spinner{width:19px;height:19px;border:2px solid var(--border);border-top-color:var(--accent);border-radius:50%;animation:spin .7s linear infinite;flex-shrink:0}
    @keyframes spin{to{transform:rotate(360deg)}}
    .loader-text{font-size:.8rem;color:var(--muted)}

    /* WELCOME */
    .welcome{background:var(--surface);border:1px solid var(--border);border-radius:var(--radius);padding:24px 18px;text-align:center}
    .welcome .big-icon{font-size:2.5rem;margin-bottom:10px}
    .welcome h2{font-size:1rem;font-weight:700;margin-bottom:6px;color:var(--accent2)}
    .welcome p{font-size:.79rem;color:var(--muted);line-height:1.7}
    .sample-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(180px,1fr));gap:8px;margin-top:15px;text-align:left}
    .sample-card{background:var(--surface2);border:1px solid var(--border);border-radius:9px;padding:10px 11px;cursor:pointer;transition:all .2s}
    .sample-card:hover{border-color:var(--accent);background:rgba(108,99,255,.08)}
    .sample-card .s-label{font-size:.63rem;font-weight:700;color:var(--accent2);text-transform:uppercase;letter-spacing:.06em;margin-bottom:3px}
    .sample-card .s-text{font-size:.75rem;color:var(--muted);line-height:1.5}

    /* CHAT */
    .chat-section{display:flex;flex-direction:column;gap:11px}
    .chat-bubble{border-radius:var(--radius);padding:12px 15px;font-size:.84rem;line-height:1.75;animation:fadeUp .3s ease}
    @keyframes fadeUp{from{opacity:0;transform:translateY(7px)}to{opacity:1;transform:translateY(0)}}
    .bubble-user{background:rgba(108,99,255,.12);border:1px solid rgba(108,99,255,.25)}
    .bubble-ai{background:var(--surface);border:1px solid var(--border)}
    .bubble-label{font-size:.65rem;font-weight:700;text-transform:uppercase;letter-spacing:.06em;margin-bottom:5px}
    .bubble-user .bubble-label{color:var(--accent2)}
    .bubble-ai .bubble-label{color:var(--green)}
    .copy-btn{background:transparent;border:1px solid var(--border);color:var(--muted);border-radius:6px;padding:4px 9px;font-size:.69rem;cursor:pointer;transition:all .2s;margin-top:7px}
    .copy-btn:hover{border-color:var(--accent);color:var(--accent2)}

    /* MARKDOWN */
    .bubble-body h1,.bubble-body h2,.bubble-body h3{margin:12px 0 5px;color:var(--accent2)}
    .bubble-body h1{font-size:1.12rem}.bubble-body h2{font-size:.98rem}.bubble-body h3{font-size:.9rem}
    .bubble-body p{margin-bottom:7px}
    .bubble-body ul,.bubble-body ol{padding-left:18px;margin-bottom:7px}
    .bubble-body li{margin-bottom:3px}
    .bubble-body strong{color:#c4b5fd}
    .bubble-body em{color:var(--accent2)}
    .bubble-body code{background:#1e2230;border:1px solid var(--border);border-radius:4px;padding:1px 5px;font-family:'Courier New',monospace;font-size:.83em;color:#86efac}
    .bubble-body pre{background:#1e2230;border:1px solid var(--border);border-radius:8px;padding:11px;overflow-x:auto;margin:7px 0}
    .bubble-body pre code{background:none;border:none;padding:0}
    .bubble-body blockquote{border-left:3px solid var(--accent);padding-left:10px;color:var(--muted);margin:7px 0;font-style:italic}
    .bubble-body hr{border:none;border-top:1px solid var(--border);margin:9px 0}
    .bubble-body table{border-collapse:collapse;width:100%;margin:7px 0;font-size:.81rem}
    .bubble-body th{background:var(--surface2);padding:6px 9px;text-align:left;border:1px solid var(--border);color:var(--accent2)}
    .bubble-body td{padding:5px 9px;border:1px solid var(--border)}
    .bubble-body tr:nth-child(even) td{background:rgba(255,255,255,.02)}

    /* FOLLOW-UP */
    .followup-row{display:none;gap:9px;align-items:center}
    .followup-row.visible{display:flex}
    .followup-input{flex:1;background:var(--surface2);border:1px solid var(--border);border-radius:9px;color:var(--text);font-size:.83rem;padding:9px 12px;outline:none;font-family:inherit;transition:border-color .2s}
    .followup-input:focus{border-color:var(--accent)}
    .followup-input::placeholder{color:var(--muted)}
    .followup-send{padding:9px 15px;border-radius:9px;background:linear-gradient(135deg,var(--accent),#818cf8);border:none;color:#fff;font-size:.81rem;font-weight:600;cursor:pointer;white-space:nowrap;transition:opacity .2s}
    .followup-send:hover{opacity:.9}

    /* RIGHT SIDEBAR */
    .sidebar-right{width:180px;flex-shrink:0;margin-left:16px;display:flex;flex-direction:column;gap:12px}
    .ad-side-sticky{position:sticky;top:80px;display:flex;flex-direction:column;gap:12px}

    /* FOOTER */
    footer{background:var(--surface);border-top:1px solid var(--border);padding:18px 16px;text-align:center;margin-top:auto}
    .footer-links{display:flex;gap:14px;justify-content:center;flex-wrap:wrap;margin:12px 0 8px}
    .footer-links a{color:var(--muted);font-size:.73rem;text-decoration:none;transition:color .2s}
    .footer-links a:hover{color:var(--accent2)}
    .footer-copy{font-size:.68rem;color:var(--muted)}

    /* RESPONSIVE */
    @media(max-width:1100px){.sidebar-right{display:none}}
    @media(max-width:768px){.sidebar-left{display:none}.subject-pills{display:flex}.app-wrapper{padding:12px 10px}}
    @media(max-width:480px){header{padding:10px 12px}.header-text h1{font-size:.9rem}.model-badge{display:none}.solve-btn{padding:8px 13px;font-size:.77rem}}
  </style>
</head>
<body>

<!-- ══ TOP AD — Leaderboard 728×90 ═════════════════════════════════════ -->
<div class="ad-wrap ad-top">
  <div class="ad-label">Advertisement</div>
  <ins class="adsbygoogle"
       style="display:inline-block;width:728px;max-width:100%;height:90px"
       data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
       data-ad-slot="1111111111"></ins>
  <script>(adsbygoogle=window.adsbygoogle||[]).push({});</script>
</div>

<!-- ══ HEADER ═══════════════════════════════════════════════════════════ -->
<header>
  <div class="logo">🎓</div>
  <div class="header-text">
    <h1>AI Smart Tutor</h1>
    <p>Hindi · English · Maths · Science · Free Help 24/7</p>
  </div>
  <div class="model-badge">✨ Gemini 3 Flash · Free</div>
</header>

<!-- ══ APP ═══════════════════════════════════════════════════════════════ -->
<div class="app-wrapper">

  <!-- LEFT SIDEBAR -->
  <aside class="sidebar-left">
    <div class="sidebar-title">📚 Subjects</div>
    <button class="subject-btn active" data-subject="general"   onclick="setSubject(this)"><span class="icon">🌐</span>General</button>
    <button class="subject-btn" data-subject="math"      onclick="setSubject(this)"><span class="icon">📐</span>Maths</button>
    <button class="subject-btn" data-subject="physics"   onclick="setSubject(this)"><span class="icon">⚛️</span>Physics</button>
    <button class="subject-btn" data-subject="chemistry" onclick="setSubject(this)"><span class="icon">🧪</span>Chemistry</button>
    <button class="subject-btn" data-subject="biology"   onclick="setSubject(this)"><span class="icon">🧬</span>Biology</button>
    <button class="subject-btn" data-subject="hindi"     onclick="setSubject(this)"><span class="icon">📖</span>Hindi</button>
    <button class="subject-btn" data-subject="english"   onclick="setSubject(this)"><span class="icon">🔤</span>English</button>
    <button class="subject-btn" data-subject="history"   onclick="setSubject(this)"><span class="icon">🏛️</span>History</button>
    <button class="subject-btn" data-subject="geography" onclick="setSubject(this)"><span class="icon">🗺️</span>Geography</button>
    <button class="subject-btn" data-subject="computer"  onclick="setSubject(this)"><span class="icon">💻</span>Computer</button>
    <button class="subject-btn" data-subject="economics" onclick="setSubject(this)"><span class="icon">📊</span>Economics</button>
    <button class="subject-btn" data-subject="civics"    onclick="setSubject(this)"><span class="icon">⚖️</span>Civics / SST</button>
    <hr class="sidebar-divider"/>
    <div class="sidebar-title">🕘 Recent</div>
    <div class="history-list" id="historyList">
      <div style="font-size:.69rem;color:var(--muted);padding:3px 5px">No history yet</div>
    </div>
    <!-- SIDEBAR AD — 160×280 -->
    <div class="ad-wrap ad-sidebar-box" style="min-height:290px;margin-top:14px">
      <div class="ad-label">Ad</div>
      <ins class="adsbygoogle"
           style="display:inline-block;width:160px;height:280px"
           data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
           data-ad-slot="2222222222"></ins>
      <script>(adsbygoogle=window.adsbygoogle||[]).push({});</script>
    </div>
  </aside>

  <!-- MAIN -->
  <main class="main">

    <!-- Mobile pills -->
    <div class="subject-pills" id="pillsRow">
      <div class="pill active" data-subject="general"   onclick="setPill(this)">🌐</div>
      <div class="pill" data-subject="math"      onclick="setPill(this)">📐 Maths</div>
      <div class="pill" data-subject="physics"   onclick="setPill(this)">⚛️ Physics</div>
      <div class="pill" data-subject="chemistry" onclick="setPill(this)">🧪 Chem</div>
      <div class="pill" data-subject="biology"   onclick="setPill(this)">🧬 Bio</div>
      <div class="pill" data-subject="hindi"     onclick="setPill(this)">📖 Hindi</div>
      <div class="pill" data-subject="english"   onclick="setPill(this)">🔤 Eng</div>
      <div class="pill" data-subject="computer"  onclick="setPill(this)">💻 CS</div>
    </div>

    <!-- Input -->
    <div class="input-card">
      <div class="input-label">
        ✏️ <span>Apna question likhein — Ctrl+Enter se Solve karo</span>
        <span style="margin-left:auto;font-size:.67rem;color:var(--accent2)" id="subjectTag">📌 General</span>
      </div>
      <textarea id="questionInput" placeholder="Koi bhi question likhein — Hindi ya English mein…&#10;e.g.  'Photosynthesis kya hai?'   |   'Solve: 2x² + 5x - 3 = 0'   |   'Newton's Laws explain karo'"></textarea>
      <div class="upload-strip">
        <label class="upload-btn" for="fileInput">📷 Image Upload</label>
        <input type="file" id="fileInput" accept="image/*" onchange="handleImage(event)"/>
        <img id="imagePreview" alt="preview"/>
        <button class="remove-img" id="removeImg" onclick="removeImage()">✕</button>
        <span id="imgLabel" style="font-size:.69rem;color:var(--muted)"></span>
      </div>
      <div class="action-row">
        <select class="lang-select" id="langSelect">
          <option value="hindi">🇮🇳 Hindi mein jawab do</option>
          <option value="english">🇬🇧 English answer</option>
          <option value="hinglish">🔀 Hinglish (Mix)</option>
        </select>
        <button class="solve-btn" id="solveBtn" onclick="solveQuestion()">🚀 Solve Karo</button>
        <button class="clear-btn" onclick="clearAll()">🗑 Clear</button>
      </div>
    </div>

    <!-- IN-FEED AD — high visibility between input and results -->
    <div class="ad-wrap ad-infeed">
      <div class="ad-label">Advertisement</div>
      <ins class="adsbygoogle"
           style="display:block;width:100%;height:90px"
           data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
           data-ad-slot="3333333333"
           data-ad-format="auto"
           data-full-width-responsive="true"></ins>
      <script>(adsbygoogle=window.adsbygoogle||[]).push({});</script>
    </div>

    <!-- Loader -->
    <div class="loader" id="loader">
      <div class="spinner"></div>
      <div class="loader-text" id="loaderText">AI soch raha hai…</div>
    </div>

    <!-- Chat area -->
    <div id="chatArea">
      <div class="welcome" id="welcomeBox">
        <div class="big-icon">🤖</div>
        <h2>AI Smart Tutor — Aapka Personal Teacher!</h2>
        <p>12 subjects cover — Step-by-step explanation milegi bilkul FREE!<br>
        Powered by <strong style="color:var(--accent2)">Gemini 3 Flash AI</strong> · No API key needed · No login required</p>
        <div class="sample-grid">
          <div class="sample-card" onclick="useSample(this)"><div class="s-label">📐 Maths</div><div class="s-text">x² - 7x + 12 = 0 solve karo step by step</div></div>
          <div class="sample-card" onclick="useSample(this)"><div class="s-label">⚛️ Physics</div><div class="s-text">Newton ke teen laws with examples explain karo</div></div>
          <div class="sample-card" onclick="useSample(this)"><div class="s-label">🧪 Chemistry</div><div class="s-text">pH scale kya hai? Acids aur bases ka fark?</div></div>
          <div class="sample-card" onclick="useSample(this)"><div class="s-label">🧬 Biology</div><div class="s-text">DNA aur RNA mein kya antar hai?</div></div>
          <div class="sample-card" onclick="useSample(this)"><div class="s-label">📖 Hindi</div><div class="s-text">Kabir ke dohe ka arth aur vyakhya samjhao</div></div>
          <div class="sample-card" onclick="useSample(this)"><div class="s-label">🔤 English</div><div class="s-text">Active and Passive Voice with 5 examples</div></div>
          <div class="sample-card" onclick="useSample(this)"><div class="s-label">🏛️ History</div><div class="s-text">1857 ki kranti ke karan aur effects</div></div>
          <div class="sample-card" onclick="useSample(this)"><div class="s-label">💻 CS</div><div class="s-text">Bubble Sort algorithm with Python code</div></div>
        </div>
      </div>
      <div class="chat-section" id="chatSection" style="display:none"></div>
    </div>

    <!-- Follow-up -->
    <div class="followup-row" id="followupRow">
      <input class="followup-input" id="followupInput" placeholder="Aur kuch poochho is topic par…" onkeydown="if(event.key==='Enter')followUp()"/>
      <button class="followup-send" onclick="followUp()">Send ↩</button>
    </div>

  </main>

  <!-- RIGHT SIDEBAR -->
  <aside class="sidebar-right">
    <div class="ad-side-sticky">
      <!-- RIGHT 300×250 -->
      <div class="ad-wrap" style="min-height:260px">
        <div class="ad-label">Ad</div>
        <ins class="adsbygoogle"
             style="display:inline-block;width:160px;height:250px"
             data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
             data-ad-slot="4444444444"></ins>
        <script>(adsbygoogle=window.adsbygoogle||[]).push({});</script>
      </div>
      <!-- SKYSCRAPER 160×600 -->
      <div class="ad-wrap" style="min-height:610px">
        <div class="ad-label">Ad</div>
        <ins class="adsbygoogle"
             style="display:inline-block;width:160px;height:600px"
             data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
             data-ad-slot="5555555555"></ins>
        <script>(adsbygoogle=window.adsbygoogle||[]).push({});</script>
      </div>
    </div>
  </aside>

</div>

<!-- ══ FOOTER ════════════════════════════════════════════════════════════ -->
<footer>
  <!-- FOOTER BANNER AD -->
  <div class="ad-wrap" style="min-height:100px;margin-bottom:14px">
    <div class="ad-label">Advertisement</div>
    <ins class="adsbygoogle"
         style="display:inline-block;width:728px;max-width:100%;height:90px"
         data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
         data-ad-slot="6666666666"></ins>
    <script>(adsbygoogle=window.adsbygoogle||[]).push({});</script>
  </div>
  <div class="footer-links">
    <a href="#">Home</a><a href="#">About</a>
    <a href="#">Privacy Policy</a><a href="#">Contact</a><a href="#">Advertise With Us</a>
  </div>
  <div class="footer-copy">© 2026 AI Smart Tutor · Free Education for All Students 🇮🇳 · Made with ❤️ in India</div>
</footer>

<script>
let currentSubject='general',conversationHistory=[],imageBase64=null,imageType=null,answerCount=0;
const SUBJECTS={
  general:{label:'🌐 General',prompt:'You are a helpful all-rounder tutor for students.'},
  math:{label:'📐 Maths',prompt:'You are an expert Mathematics teacher. Show full step-by-step solutions. Use LaTeX \\( \\) inline and \\[ \\] for display equations.'},
  physics:{label:'⚛️ Physics',prompt:'You are an expert Physics teacher. Explain with formulas, real-world examples, step-by-step derivations. Use LaTeX for equations.'},
  chemistry:{label:'🧪 Chemistry',prompt:'You are an expert Chemistry teacher. Explain reactions, mechanisms and concepts with proper notation.'},
  biology:{label:'🧬 Biology',prompt:'You are an expert Biology teacher. Explain concepts clearly with real-life examples.'},
  hindi:{label:'📖 Hindi',prompt:'Aap ek expert Hindi teacher hain. Vyakaran, sahitya, kavita, nibandh sab clearly samjhaiye Devanagari mein.'},
  english:{label:'🔤 English',prompt:'You are an expert English teacher. Help with grammar, literature, essays and writing.'},
  history:{label:'🏛️ History',prompt:'You are an expert History teacher. Explain events, causes, effects clearly.'},
  geography:{label:'🗺️ Geography',prompt:'You are an expert Geography teacher. Explain physical and human geography clearly.'},
  computer:{label:'💻 Computer',prompt:'You are an expert CS teacher. Explain programming and algorithms with working code examples.'},
  economics:{label:'📊 Economics',prompt:'You are an expert Economics teacher. Explain concepts with real-world examples.'},
  civics:{label:'⚖️ Civics',prompt:'You are an expert Civics teacher. Explain government, rights and social science clearly.'},
};
function setSubject(btn){document.querySelectorAll('.subject-btn').forEach(b=>b.classList.remove('active'));btn.classList.add('active');currentSubject=btn.dataset.subject;document.getElementById('subjectTag').textContent='📌 '+SUBJECTS[currentSubject].label;syncPills();}
function setPill(pill){document.querySelectorAll('.pill').forEach(p=>p.classList.remove('active'));pill.classList.add('active');currentSubject=pill.dataset.subject;document.getElementById('subjectTag').textContent='📌 '+SUBJECTS[currentSubject].label;syncSidebar();}
function syncPills(){document.querySelectorAll('.pill').forEach(p=>p.classList.toggle('active',p.dataset.subject===currentSubject));}
function syncSidebar(){document.querySelectorAll('.subject-btn').forEach(b=>b.classList.toggle('active',b.dataset.subject===currentSubject));}
function handleImage(e){const file=e.target.files[0];if(!file)return;const r=new FileReader();r.onload=ev=>{imageBase64=ev.target.result.split(',')[1];imageType=file.type;const p=document.getElementById('imagePreview');p.src=ev.target.result;p.style.display='block';document.getElementById('removeImg').style.display='inline';document.getElementById('imgLabel').textContent='✔ '+file.name;};r.readAsDataURL(file);}
function removeImage(){imageBase64=null;imageType=null;document.getElementById('imagePreview').style.display='none';document.getElementById('removeImg').style.display='none';document.getElementById('imgLabel').textContent='';document.getElementById('fileInput').value='';}
function useSample(card){document.getElementById('questionInput').value=card.querySelector('.s-text').textContent.trim();document.getElementById('questionInput').focus();}
function buildSystem(lang){const base=SUBJECTS[currentSubject]?.prompt||SUBJECTS.general.prompt;const ln=lang==='hindi'?'Answer in clear Hindi (Devanagari script).':lang==='hinglish'?'Answer in Hinglish — mix Hindi (Roman) and English, friendly tone.':'Answer in clear English.';return`${base}\n${ln}\nFormat with markdown: ## headings, **bold** key terms, numbered steps, bullet points, code blocks, tables. For math use LaTeX. Be thorough yet student-friendly. End with a motivating line.`;}
async function solveQuestion(){
  const q=document.getElementById('questionInput').value.trim();if(!q){alert('Please enter a question!');return;}
  const lang=document.getElementById('langSelect').value;
  showLoader('AI '+SUBJECTS[currentSubject].label+' question solve kar raha hai…');
  document.getElementById('solveBtn').disabled=true;
  document.getElementById('welcomeBox').style.display='none';
  const cs=document.getElementById('chatSection');cs.style.display='flex';
  addBubble('user',(imageBase64?'📷 [Image attached]\n\n':'')+q);
  try{
    const userContent=imageBase64?`[Image attached]\n\n${q}`:q;
    conversationHistory.push({role:'user',content:userContent});
    const messages=[{role:'system',content:buildSystem(lang)},...conversationHistory];
    let aiReply='';
    const container=addBubble('ai','');
    const bodyEl=container.querySelector('.bubble-body');
    const resp=await puter.ai.chat(messages,{model:'gemini-3-flash-preview',stream:true});
    for await(const chunk of resp){if(chunk?.text){aiReply+=chunk.text;bodyEl.innerHTML=md2html(aiReply);if(window.MathJax)MathJax.typesetPromise([bodyEl]).catch(()=>{});}}
    conversationHistory.push({role:'assistant',content:aiReply});
    addToHistory(q);
    document.getElementById('followupRow').classList.add('visible');
    answerCount++;
    if(answerCount%2===0)injectMidAd();
  }catch(err){console.error(err);addBubble('ai',`**❌ Error:** ${err.message||'Kuch gadbad ho gayi, dobara try karein.'}`);}
  hideLoader();document.getElementById('solveBtn').disabled=false;
}
function injectMidAd(){
  const cs=document.getElementById('chatSection');
  const d=document.createElement('div');
  d.className='ad-wrap ad-inarticle';
  d.innerHTML=`<div class="ad-label">Advertisement</div><ins class="adsbygoogle" style="display:block;width:100%;height:90px" data-ad-client="ca-pub-XXXXXXXXXXXXXXXX" data-ad-slot="7777777777" data-ad-format="auto" data-full-width-responsive="true"></ins>`;
  cs.appendChild(d);
  try{(window.adsbygoogle=window.adsbygoogle||[]).push({});}catch(e){}
  d.scrollIntoView({behavior:'smooth',block:'end'});
}
async function followUp(){const q=document.getElementById('followupInput').value.trim();if(!q)return;document.getElementById('followupInput').value='';document.getElementById('questionInput').value=q;await solveQuestion();}
function clearAll(){document.getElementById('questionInput').value='';document.getElementById('chatSection').innerHTML='';document.getElementById('chatSection').style.display='none';document.getElementById('welcomeBox').style.display='block';document.getElementById('followupRow').classList.remove('visible');conversationHistory=[];answerCount=0;removeImage();}
function addBubble(role,text){
  const cs=document.getElementById('chatSection');
  const div=document.createElement('div');div.className=`chat-bubble bubble-${role}`;
  div.innerHTML=`<div class="bubble-label">${role==='user'?'👤 Aapka Question':'🤖 AI Tutor'}</div><div class="bubble-body">${role==='user'?esc(text):md2html(text)}</div>${role==='ai'?`<button class="copy-btn" onclick="copyBubble(this)">📋 Copy Answer</button>`:''}`;
  cs.appendChild(div);div.scrollIntoView({behavior:'smooth',block:'end'});return div;
}
function copyBubble(btn){const t=btn.closest('.chat-bubble').querySelector('.bubble-body').innerText;navigator.clipboard.writeText(t).then(()=>{btn.textContent='✅ Copied!';setTimeout(()=>btn.textContent='📋 Copy Answer',2000);});}
function addToHistory(q){const list=document.getElementById('historyList');const empty=list.querySelector('div[style]');if(empty)empty.remove();const item=document.createElement('div');item.className='history-item';item.title=q;item.textContent=q.length>32?q.slice(0,32)+'…':q;item.onclick=()=>{document.getElementById('questionInput').value=q;};list.insertBefore(item,list.firstChild);while(list.children.length>8)list.removeChild(list.lastChild);}
function showLoader(msg){document.getElementById('loaderText').textContent=msg;document.getElementById('loader').classList.add('visible');}
function hideLoader(){document.getElementById('loader').classList.remove('visible');}
function md2html(md){
  if(!md)return'';let h=md;
  const lt=[];
  h=h.replace(/\\\[([\s\S]*?)\\\]/g,(_,m)=>{lt.push(`\\[${m}\\]`);return`__L${lt.length-1}__`;});
  h=h.replace(/\\\((.+?)\\\)/g,(_,m)=>{lt.push(`\\(${m}\\)`);return`__L${lt.length-1}__`;});
  h=h.replace(/```(\w*)\n?([\s\S]*?)```/g,(_,l,c)=>`<pre><code>${esc(c.trim())}</code></pre>`);
  h=h.replace(/`([^`]+)`/g,'<code>$1</code>');
  h=h.replace(/^#{3,} (.+)$/gm,'<h3>$1</h3>');
  h=h.replace(/^## (.+)$/gm,'<h2>$1</h2>');
  h=h.replace(/^# (.+)$/gm,'<h1>$1</h1>');
  h=h.replace(/\*\*\*(.+?)\*\*\*/g,'<strong><em>$1</em></strong>');
  h=h.replace(/\*\*(.+?)\*\*/g,'<strong>$1</strong>');
  h=h.replace(/__(.+?)__/g,'<strong>$1</strong>');
  h=h.replace(/\*(.+?)\*/g,'<em>$1</em>');
  h=h.replace(/^> (.+)$/gm,'<blockquote>$1</blockquote>');
  h=h.replace(/^---$/gm,'<hr/>');
  h=h.replace(/((?:^\d+\. .+\n?)+)/gm,m=>'<ol>'+m.trim().split('\n').map(l=>'<li>'+l.replace(/^\d+\. /,'')).join('')+'</ol>');
  h=h.replace(/((?:^[*\-] .+\n?)+)/gm,m=>'<ul>'+m.trim().split('\n').map(l=>'<li>'+l.replace(/^[*\-] /,'')).join('')+'</ul>');
  h=h.split(/\n\n+/).map(b=>{b=b.trim();if(!b||b.startsWith('<'))return b;return'<p>'+b+'</p>';}).join('');
  h=h.replace(/([^>])\n([^<])/g,'$1<br>$2');
  h=h.replace(/__L(\d+)__/g,(_,i)=>lt[+i]);
  return h;
}
function esc(t){return String(t).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;').replace(/\n/g,'<br>');}
document.getElementById('questionInput').addEventListener('keydown',e=>{if(e.key==='Enter'&&(e.ctrlKey||e.metaKey))solveQuestion();});
</script>
</body>
</html>

``