# Aesthetic_login_page
"A beautiful login page built using HTML and CSS"🌸

<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Aesthetic Login Page</title>

  <!-- Google Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&family=Inter:wght@400;600&display=swap" rel="stylesheet">

  <style>
    :root{
      --bg1: #f8f7ff;
      --bg2: #fff6fb;
      --accent: #7c5cff;
      --accent-2: #ff7ab6;
      --muted: #8b8b9a;
      --card-bg: rgba(255,255,255,0.65);
      --glass: rgba(255,255,255,0.12);
      --shadow: 0 8px 30px rgba(31, 38, 135, 0.08);
    }

    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      font-family: 'Poppins', 'Inter', system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
      background: radial-gradient(1200px 600px at 10% 20%, rgba(124,92,255,0.09), transparent 8%),
                  radial-gradient(900px 500px at 90% 80%, rgba(255,122,182,0.06), transparent 6%),
                  linear-gradient(180deg,var(--bg1), var(--bg2));
      display:flex;
      align-items:center;
      justify-content:center;
      padding:48px;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
    }

    .container{
      width:100%;
      max-width:980px;
      display:grid;
      grid-template-columns: 1fr 420px;
      gap:40px;
      align-items:center;
    }

    /* Left — illustration / promo */
    .promo{
      padding:40px;
      border-radius:20px;
      background: linear-gradient(135deg, rgba(124,92,255,0.06), rgba(255,122,182,0.04));
      box-shadow: var(--shadow);
      min-height:360px;
      display:flex;
      flex-direction:column;
      justify-content:center;
      gap:20px;
    }
    .promo h1{
      margin:0;
      font-size:28px;
      line-height:1.05;
      color:#221d3b;
      font-weight:700;
      letter-spacing:-0.2px;
    }
    .promo p{margin:0;color:var(--muted);font-size:15px}
    .features{display:flex;gap:12px;margin-top:18px;flex-wrap:wrap}
    .chip{background:transparent;padding:8px 12px;border-radius:999px;border:1px solid rgba(0,0,0,0.06);font-weight:600;font-size:13px;color:#342e4b}

    /* Right — card */
    .card{
      padding:28px;
      border-radius:18px;
      background: linear-gradient(180deg, rgba(255,255,255,0.9), rgba(255,255,255,0.85));
      backdrop-filter: blur(8px) saturate(120%);
      box-shadow: 0 10px 40px rgba(65,60,120,0.08);
      border: 1px solid rgba(124,92,255,0.08);
    }

    .brand{display:flex;align-items:center;gap:12px;margin-bottom:8px}
    .logo{width:42px;height:42px;border-radius:10px;display:inline-grid;place-items:center;background:linear-gradient(135deg,var(--accent),var(--accent-2));color:white;font-weight:700}
    .brand h2{margin:0;font-size:18px}
    .brand p{margin:0;color:var(--muted);font-size:13px}

    form{display:flex;flex-direction:column;gap:14px;margin-top:8px}

    .input-wrap{position:relative}
    label{display:block;font-size:13px;color:var(--muted);margin-bottom:6px}
    input[type="text"], input[type="password"], input[type="email"]{
      width:100%;
      padding:14px 44px 14px 14px;
      border-radius:12px;
      border:1px solid rgba(34,29,59,0.08);
      background:linear-gradient(180deg, rgba(255,255,255,0.6), rgba(255,255,255,0.5));
      font-size:15px;
      outline:none;
      transition:box-shadow .18s, transform .12s, border-color .12s;
    }
    input::placeholder{color:#bdbbd0}
    input:focus{box-shadow:0 8px 28px rgba(124,92,255,0.08);border-color:rgba(124,92,255,0.18);transform:translateY(-1px)}

    .icon{
      position:absolute;right:12px;top:36px;transform:translateY(-50%);width:20px;height:20px;opacity:0.8;pointer-events:none
    }

    .row{display:flex;gap:12px;align-items:center;justify-content:space-between}
    .remember{display:flex;gap:8px;align-items:center}
    .remember input{width:16px;height:16px}
    .forgot{font-size:13px;color:var(--muted);text-decoration:none}

    button[type="submit"]{
      width:100%;padding:12px;border-radius:12px;border:0;font-weight:700;font-size:15px;cursor:pointer;
      background:linear-gradient(90deg,var(--accent),var(--accent-2));color:white;box-shadow:0 8px 20px rgba(124,92,255,0.18);
      transition:transform .12s, box-shadow .12s;
    }
    button[type="submit"]:active{transform:translateY(1px)}

    .alt{display:flex;align-items:center;gap:12px;margin-top:8px}
    .alt .line{flex:1;height:1px;background:linear-gradient(90deg,transparent,#e7e7ee,transparent)}
    .socials{display:flex;gap:10px}
    .socials button{padding:10px;border-radius:10px;border:1px solid rgba(34,29,59,0.06);background:transparent;cursor:pointer}

    .small{font-size:13px;color:var(--muted);text-align:center;margin-top:12px}

    /* Responsive */
    @media (max-width:900px){
      .container{grid-template-columns:1fr;}
      .promo{order:2}
    }
  </style>
</head>
<body>
  <main class="container">

    <section class="promo" aria-hidden="true">
      <h1>Welcome back ✨</h1>
      <p>Sign in to continue to your beautiful workspace. Keep your ideas safe and spark creativity with a calm, clean environment.</p>
      <div class="features">
        <span class="chip">Fast login</span>
        <span class="chip">Secure</span>
        <span class="chip">Minimal UI</span>
        <span class="chip">Responsive</span>
      </div>
    </section>

    <aside class="card" aria-label="login form">
      <div class="brand">
        <div class="logo">A</div>
        <div>
          <h2>Arcadia</h2>
          <p>Sign in to your account</p>
        </div>
      </div>

      <form id="loginForm" onsubmit="handleSubmit(event)">
        <div class="input-wrap">
          <label for="email">Email</label>
          <input id="email" name="email" type="email" placeholder="you@domain.com" required />
          <svg class="icon" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M3 8.5L12 13L21 8.5" stroke="#555" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round"/></svg>
        </div>

        <div class="input-wrap">
          <label for="password">Password</label>
          <input id="password" name="password" type="password" placeholder="••••••••" required minlength="6" />
          <button type="button" aria-label="toggle password" onclick="togglePassword()" style="position:absolute;right:10px;top:34px;transform:translateY(-50%);background:transparent;border:0;padding:6px;cursor:pointer">
            <svg id="eyeIcon" width="18" height="18" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M2 12s4-7 10-7 10 7 10 7-4 7-10 7S2 12 2 12z" stroke="#555" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"/><circle cx="12" cy="12" r="3" stroke="#555" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"/></svg>
          </button>
        </div>

        <div class="row">
          <label class="remember"><input type="checkbox" name="remember" /> Remember me</label>
          <a class="forgot" href="#">Forgot?</a>
        </div>

        <button type="submit">Sign in</button>

        <div class="alt">
          <div class="line"></div>
          <div style="font-size:13px;color:var(--muted)">or</div>
          <div class="line"></div>
        </div>

        <div class="socials" style="margin-top:6px">
          <button type="button" title="Sign in with Google">G</button>
          <button type="button" title="Sign in with Apple"></button>
          <button type="button" title="Sign in with GitHub">GH</button>
        </div>

        <div class="small">Don't have an account? <a href="#">Create one</a></div>
      </form>
    </aside>

  </main>

  <script>
    function togglePassword(){
      const pw = document.getElementById('password');
      const eye = document.getElementById('eyeIcon');
      if(pw.type === 'password'){
        pw.type = 'text';
        eye.innerHTML = '<path d="M3 12s4-7 9-7 9 7 9 7-4 7-9 7-9-7-9-7z" stroke="#555" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"/><path d="M1 1l22 22" stroke="#555" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"/>';
      } else {
        pw.type = 'password';
        eye.innerHTML = '<path d="M2 12s4-7 10-7 10 7 10 7-4 7-10 7S2 12 2 12z" stroke="#555" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"/><circle cx="12" cy="12" r="3" stroke="#555" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"/>';
      }
    }

    function handleSubmit(e){
      e.preventDefault();
      const form = e.target;
      const email = form.email.value.trim();
      const password = form.password.value;

      // Basic validation
      if(!email || password.length < 6){
        alert('Please enter a valid email and a password with at least 6 characters.');
        return;
      }

      // Here you would normally send data to your server. For demo, we show a subtle success animation.
      const btn = form.querySelector('button[type="submit"]');
      btn.textContent = 'Signing in...';
      btn.disabled = true;

      setTimeout(()=>{
        btn.textContent = 'Welcome ✨';
        btn.style.boxShadow = '0 10px 30px rgba(124,92,255,0.22)';
      }, 900);

      // Reset after a bit (demo)
      setTimeout(()=>{
        btn.textContent = 'Sign in';
        btn.disabled = false;
      }, 2300);
    }
  </script>
</body>
</html>