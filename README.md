# gloom-bloom-social
A gothic social community for alternative people.
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#100817">
<title>Gloom Bloom Social</title>
<style>
:root {
  --bg:#100817;
  --panel:#1b1024;
  --purple:#9b59d0;
  --light:#d7a8ff;
  --text:#f5eefa;
  --muted:#ad9bb7;
}
* { box-sizing:border-box; }
body {
  margin:0;
  background:var(--bg);
  color:var(--text);
  font-family:Arial,sans-serif;
}
header {
  padding:18px;
  background:#160d1e;
  border-bottom:1px solid #39234a;
  display:flex;
  justify-content:space-between;
  align-items:center;
  flex-wrap:wrap;
  gap:12px;
}
.logo {
  font-size:22px;
  font-weight:bold;
  color:var(--light);
  letter-spacing:1px;
}
nav { display:flex; gap:16px; flex-wrap:wrap; }
nav a {
  color:var(--text);
  text-decoration:none;
  font-size:14px;
}
nav a:hover { color:var(--light); }
.hero {
  text-align:center;
  padding:65px 20px;
  background:linear-gradient(140deg,#170c20,#321447,#12091a);
}
.hero h1 {
  font-size:clamp(32px,7vw,58px);
  margin:0 0 15px;
  color:var(--light);
}
.hero p {
  color:#e0cce9;
  line-height:1.7;
  max-width:550px;
  margin:0 auto 25px;
}
.button {
  display:inline-block;
  background:var(--purple);
  color:white;
  padding:13px 22px;
  border:0;
  border-radius:8px;
  text-decoration:none;
  font-weight:bold;
  cursor:pointer;
}
.button:hover { background:#b47ae4; }
.secondary {
  background:transparent;
  border:1px solid var(--purple);
  margin-left:8px;
}
.container {
  max-width:900px;
  margin:35px auto;
  padding:0 16px;
}
h2 { color:var(--light); }
.card {
  background:var(--panel);
  border:1px solid #39234a;
  border-radius:12px;
  padding:20px;
  margin-bottom:18px;
}
.card p { color:#ddcfe5; line-height:1.6; }
.post-head {
  display:flex;
  align-items:center;
  gap:12px;
}
.avatar {
  width:43px;
  height:43px;
  border-radius:50%;
  background:#65358a;
  display:grid;
  place-items:center;
  font-size:20px;
}
.username { font-weight:bold; }
.time { color:var(--muted); font-size:12px; }
.actions {
  display:flex;
  gap:18px;
  margin-top:15px;
}
.actions button {
  background:none;
  border:0;
  color:var(--light);
  cursor:pointer;
  font-size:14px;
}
.features {
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(210px,1fr));
  gap:15px;
}
.feature {
  background:var(--panel);
  padding:20px;
  border-radius:10px;
  border:1px solid #39234a;
}
.feature h3 { color:var(--light); }
footer {
  text-align:center;
  padding:30px 15px;
  border-top:1px solid #39234a;
  color:var(--muted);
  margin-top:50px;
}
@media(max-width:500px) {
  header { justify-content:center; }
  nav { justify-content:center; }
  .hero { padding:48px 15px; }
}
</style>
</head>
<body>

<header>
  <div class="logo">🖤 GLOOM BLOOM</div>
  <nav>
    <a href="#home">Home</a>
    <a href="#community">Community</a>
    <a href="#feed">Feed</a>
    <a href="#about">About</a>
  </nav>
</header>

<section class="hero" id="home">
  <h1>Gloom Bloom Social</h1>
  <p>Your feed, after dark.
  Find your people. Share your creativity.
  Be yourself without fitting into the ordinary.</p>
  <a class="button" href="#community">Explore Community</a>
  <a class="button secondary" href="#feed">View Feed</a>
</section>

<main class="container">

<section id="community">
  <h2>Welcome to the alternative side.</h2>
  <p style="color:#ad9bb7;line-height:1.7">
    A community for goths, emos, alternative artists,
    music lovers, and beautiful misfits.
  </p>
  <div class="features">
    <div class="feature">
      <h3>🎨 Dark Art</h3>
      <p>Showcase your artwork, designs, and creativity.</p>
    </div>
    <div class="feature">
      <h3>🎸 Music</h3>
      <p>Connect through metal, emo, screamo, and alternative music.</p>
    </div>
    <div class="feature">
      <h3>🖤 Community</h3>
      <p>Meet people who appreciate your individuality.</p>
    </div>
  </div>
</section>

<section id="feed" style="margin-top:40px">
  <h2>Community Feed</h2>
  <div class="card">
    <div class="post-head">
      <div class="avatar">🦇</div>
      <div>
        <div class="username">Gloom Bloom Community</div>
        <div class="time">Welcome post</div>
      </div>
    </div>
    <p>Welcome to Gloom Bloom Social! 🖤
    This is where alternative souls come together.
    Share your art, music, thoughts, and individuality.
    Your darkness belongs here.</p>
    <div class="actions">
      <button onclick="likePost(this)">♡ Like 0</button>
      <button onclick="alert('Member comments are coming soon!')">Comment</button>
      <button onclick="alert('Sharing is coming soon!')">Share</button>
    </div>
  </div>
</section>

<section id="about" style="margin-top:40px">
  <div class="card">
    <h2>Be different. Be yourself.</h2>
    <p>Gloom Bloom Social is being built as a home for
    alternative communities, creativity, music, and friendships.</p>
    <p><strong>Your feed, after dark.</strong></p>
  </div>
</section>

</main>

<footer>
  <p>🖤 Gloom Bloom Social</p>
  <p>Your feed, after dark.</p>
  <p>© 2026 Gloom Bloom Social</p>
</footer>

<script>
function likePost(button) {
  let count = Number(button.dataset.count || 0);
  count++;
  button.dataset.count = count;
  button.textContent = "♥ Like " + count;
}
</script>

</body>
</html>
