# Ex08 Event Registration Web Application
## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Aurora Night 2K26</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@400;500;600;700&display=swap');

*{margin:0;padding:0;box-sizing:border-box}
body{
  background:#070a1a;color:#fff;
  font-family:'DM Sans',sans-serif;
  overflow-x:hidden;
}
:root{
  --bg:#070a1a;
  --panel:#13162d;
  --purple:#7049e8;
  --cyan:#21c5ef;
  --muted:#a5abc2;
}
.page{
  display:none;min-height:100vh;
  position:relative;overflow:hidden;
  padding:35px 5.5% 55px;
}
.page.active{display:block}
button{font-family:inherit;cursor:pointer}
button:focus-visible,a:focus-visible,input:focus-visible{
  outline:2px solid var(--cyan);outline-offset:4px
}

/* SHARED HEADER */
header{
  height:75px;display:flex;align-items:center;
  justify-content:space-between;
  border-bottom:1px solid #242943;
  position:relative;z-index:5;
}
.brand{display:flex;align-items:center;gap:12px}
.brand-symbol{font-size:32px;color:#8c71ff}
.brand-name{
  font:700 21px 'Space Grotesk',sans-serif;
  letter-spacing:2px
}
.brand-year{font-size:10px;color:#9da4bd;letter-spacing:3px}
.brand-text{display:flex;flex-direction:column;gap:3px}
nav{display:flex;gap:36px}
nav button{
  background:none;border:0;color:#c5c9d9;
  font-size:12px;letter-spacing:1px;
  transition:.2s
}
nav button:hover,nav button.current{color:#54cfff}

/* COMMON */
.eyebrow{
  color:#62cafa;font-size:12px;
  letter-spacing:3px;font-weight:700;
  margin-bottom:22px
}
h1,h2,h3{font-family:'Space Grotesk',sans-serif}
.gradient-text{
  background:linear-gradient(100deg,#9d77ff,#48cfff);
  -webkit-background-clip:text;background-clip:text;
  color:transparent
}
.primary-btn{
  border:1px solid #478cff;border-radius:9px;
  padding:17px 27px;color:white;
  background:linear-gradient(110deg,#4a40e0,#0d94e8);
  font-weight:700;letter-spacing:.5px;
  box-shadow:0 0 25px #2769d64a;
  transition:.25s
}
.primary-btn:hover{transform:translateY(-3px);box-shadow:0 0 35px #348bff77}
footer{
  margin-top:65px;text-align:center;
  color:#777f9b;font-size:11px;letter-spacing:2px
}

/* HOME */
#home{isolation:isolate}
.aurora{
  position:absolute;z-index:-1;border-radius:50%;
  filter:blur(90px);pointer-events:none
}
.glow-one{width:420px;height:420px;background:#5126a5;
  opacity:.32;top:130px;right:5%}
.glow-two{width:350px;height:350px;background:#007eaa;
  opacity:.23;bottom:0;left:5%}
.home-content{padding-top:95px;max-width:760px}
.capsule{
  display:inline-block;padding:10px 18px;
  border:1px solid #5545a5;border-radius:30px;
  background:#17142e;color:#b9a8ff;
  font-size:11px;letter-spacing:2px;margin-bottom:35px
}
.home-content h1{
  font-size:clamp(60px,9vw,112px);
  line-height:.91;letter-spacing:-5px;
}
.home-content h1 span{display:block}
.hero-description{
  color:#b0b6ca;line-height:1.8;
  font-size:17px;margin:30px 0 22px
}
.event-status{font-size:11px;color:#7d8da9;letter-spacing:2px;margin-bottom:30px}
.home-actions{display:flex;align-items:center;gap:30px;flex-wrap:wrap}
.text-btn{
  border:0;background:none;color:#8dcfff;
  font-weight:700;font-size:12px;letter-spacing:1px
}
.event-card{
  position:absolute;right:7%;top:33%;
  width:280px;height:280px;border-radius:24px;
  border:1px solid #5752a7;
  background:linear-gradient(145deg,#201746,#101b37 65%,#102c47);
  display:flex;flex-direction:column;
  justify-content:center;align-items:center;
  box-shadow:0 0 70px #5542b633;
  transform:rotate(5deg)
}
.event-card small{color:#aab5d1;letter-spacing:2px;font-size:10px}
.event-card strong{
  font:700 82px 'Space Grotesk',sans-serif;
  background:linear-gradient(120deg,#a17cff,#42d7ff);
  color:transparent;background-clip:text;
}
.highlights{
  display:grid;grid-template-columns:repeat(3,1fr);
  gap:18px;margin-top:85px;position:relative
}
.highlight{
  border:1px solid #282e4b;background:#11162b;
  border-radius:13px;padding:22px
}
.highlight small{color:#64caff;letter-spacing:2px}
.highlight h3{font-size:18px;margin:12px 0 7px}
.highlight p{font-size:13px;color:var(--muted)}

/* ABOUT */
.section-title{
  font-size:clamp(42px,6vw,70px);
  letter-spacing:-2px;margin-bottom:20px
}
.about-layout{
  display:grid;grid-template-columns:1.3fr .8fr;
  gap:35px;margin-top:95px;align-items:center
}
.about-panel,.side-panel{
  background:#11162b;border:1px solid #2a3150;
  border-radius:18px;padding:38px
}
.about-panel p{
  font-size:17px;line-height:2;color:#b4bad0
}
.about-note{margin-top:25px;color:#64caff!important;font-size:13px!important}
.side-panel{
  min-height:300px;display:flex;flex-direction:column;
  justify-content:center;
  background:linear-gradient(145deg,#171536,#101c32)
}
.side-panel h2{font-size:38px;line-height:1.2}
.side-panel p{color:#9da8c3;margin-top:20px;line-height:1.8}

/* SCHEDULE */
.schedule-content{margin-top:75px}
.schedule-subtitle{color:#aab2c8;font-size:17px;margin:20px 0 38px}
.schedule-list{display:grid;gap:20px}
.schedule-row{
  display:grid;grid-template-columns:60px 1fr 130px;
  align-items:center;gap:20px;
  padding:22px 28px;border-radius:12px;
  background:#13162d;border:1px solid #286c91;
  box-shadow:0 0 16px #1c9bd01c;
}
.schedule-number{color:#54caff;font-size:17px;font-weight:700}
.schedule-row h3{font-size:19px}
.schedule-row p{color:#9ea8c1;font-size:13px;margin-top:7px}
.schedule-time{text-align:right;color:#69d4ff;font-weight:700}

/* REGISTRATION */
.registration-layout{
  display:grid;grid-template-columns:1.5fr .7fr;
  gap:30px;margin-top:50px;align-items:stretch
}
.form-panel,.info-panel{
  background:#11162b;border:1px solid #2b3150;
  border-radius:17px;padding:35px
}
.form-grid{display:grid;grid-template-columns:1fr 1fr;gap:23px}
.field{display:flex;flex-direction:column;gap:10px}
.field.full{grid-column:1/-1}
.field label{
  font-size:11px;font-weight:700;
  letter-spacing:1.5px;color:#d2d7e7
}
.field input{
  width:100%;height:52px;border-radius:7px;
  border:1px solid #343d60;background:#0b1023;
  color:white;padding:0 15px;font-size:14px;
}
.field input::placeholder{color:#707b99}
.registration-note{font-size:12px;color:#9ba6bf;margin:24px 0}
.info-panel{
  display:flex;flex-direction:column;
  justify-content:center;
  background:linear-gradient(145deg,#211642,#10213b)
}
.info-panel .eyebrow{margin-bottom:20px}
.info-panel h2{font-size:42px;line-height:1.2}
.info-panel p{color:#aeb8ce;line-height:1.8;margin-top:20px}

/* CONFIRMATION */
#confirmation{
  min-height:100vh;text-align:center;
  display:none;align-items:center;justify-content:center;
  flex-direction:column
}
#confirmation.active{display:flex}
.confirmation-glow{
  position:absolute;width:450px;height:450px;
  background:#5428a8;filter:blur(130px);
  opacity:.25;z-index:-1
}
.confirmation-brand{
  position:absolute;top:45px;left:5%;
  color:#c2b3ff;letter-spacing:2px;font-weight:700
}
.success-circle{
  width:120px;height:120px;border-radius:50%;
  background:#123c37;border:2px solid #37c99a;
  color:#56e0ad;display:grid;place-items:center;
  font-size:65px;margin-bottom:40px;
  box-shadow:0 0 45px #2cbb8650
}
#confirmation h1{font-size:clamp(38px,6vw,60px)}
#confirmation p{color:#adb6ca;font-size:17px;margin-top:20px;line-height:1.7}
#confirmation .primary-btn{margin-top:40px}
.confirmation-footer{
  position:absolute;bottom:45px;font-size:11px;
  color:#78829e;letter-spacing:2px
}

/* RESPONSIVE */
@media(max-width:900px){
  .event-card{position:relative;right:auto;top:auto;
    margin:55px auto 0;width:220px;height:220px}
  .home-content{padding-top:70px}
  .highlights{margin-top:50px}
  .about-layout,.registration-layout{grid-template-columns:1fr}
  .about-layout{margin-top:55px}
}
@media(max-width:600px){
  .page{padding:20px 5% 40px}
  header{height:auto;padding-bottom:18px;align-items:flex-start;gap:15px;flex-direction:column}
  nav{width:100%;justify-content:space-between;gap:8px}
  nav button{font-size:10px}
  .home-content h1{letter-spacing:-3px}
  .hero-description{font-size:15px}
  .highlights{grid-template-columns:1fr}
  .about-panel,.side-panel,.form-panel,.info-panel{padding:24px}
  .schedule-row{grid-template-columns:35px 1fr;gap:12px;padding:18px}
  .schedule-time{grid-column:2;text-align:left}
  .form-grid{grid-template-columns:1fr}
  .field.full{grid-column:auto}
  .registration-layout{margin-top:35px}
  .confirmation-brand{top:25px}
  #confirmation{padding:25px}
}
</style>
</head>

<body>

<!-- HOME PAGE -->
<section class="page active" id="home">
<div class="aurora glow-one"></div>
<div class="aurora glow-two"></div>

<header>
  <div class="brand">
    <span class="brand-symbol">✦</span>
    <div class="brand-text">
      <span class="brand-name">AURORA</span>
      <span class="brand-year">NIGHT 2K26</span>
    </div>
  </div>
  <nav>
    <button class="current" onclick="showPage('home')">HOME</button>
    <button onclick="showPage('about')">ABOUT</button>
    <button onclick="showPage('schedule')">SCHEDULE</button>
    <button onclick="showPage('register')">REGISTER</button>
  </nav>
</header>

<div class="home-content">
  <div class="capsule">✦ &nbsp; THE CAMPUS COMES ALIVE</div>
  <h1><span>A NIGHT</span><span class="gradient-text">BEYOND</span><span>ORDINARY.</span></h1>
  <p class="hero-description">
    Music. Movement. Magic.<br>
    A night of talent, creativity and campus spirit.
  </p>
  <p class="event-status">DATE ANNOUNCEMENT SOON &nbsp; • &nbsp; SAVE YOUR SPOT</p>
  <div class="home-actions">
    <button class="primary-btn" onclick="showPage('register')">Register Now →</button>
    <button class="text-btn" onclick="showPage('schedule')">EXPLORE THE LINEUP ↗</button>
  </div>
</div>

<div class="event-card">
  <small>AURORA NIGHT • CULTURAL FEST</small>
  <strong>2K26</strong>
</div>

<div class="highlights">
  <div class="highlight">
    <small>01</small><h3>LIVE MUSIC</h3>
    <p>Feel every beat. Own the night.</p>
  </div>
  <div class="highlight">
    <small>02</small><h3>DANCE &amp; SHOWS</h3>
    <p>Big talent. Bigger performances.</p>
  </div>
  <div class="highlight">
    <small>03</small><h3>CAMPUS VIBES</h3>
    <p>Friends, fun and memories for life.</p>
  </div>
</div>
<footer>AURORA NIGHT 2K26 • ONE CAMPUS. COUNTLESS MOMENTS.</footer>
</section>

<!-- ABOUT PAGE -->
<section class="page" id="about">
<header>
  <div class="brand">
    <span class="brand-symbol">✦</span>
    <div class="brand-text"><span class="brand-name">AURORA</span><span class="brand-year">NIGHT 2K26</span></div>
  </div>
  <nav>
    <button onclick="showPage('home')">HOME</button>
    <button class="current" onclick="showPage('about')">ABOUT</button>
    <button onclick="showPage('schedule')">SCHEDULE</button>
    <button onclick="showPage('register')">REGISTER</button>
  </nav>
</header>

<div class="about-layout">
  <div>
    <div class="eyebrow">✦ &nbsp; DISCOVER THE EXPERIENCE</div>
    <h1 class="section-title">MORE THAN<br><span class="gradient-text">AN EVENT.</span></h1>
    <div class="about-panel">
      <p>
        Aurora Night 2K26 is a celebration of music, movement,
        creativity and campus spirit. It brings people together
        for an evening filled with exciting performances,
        unforgettable moments and shared experiences.
      </p>
      <p class="about-note">One night. Countless memories. An experience to remember.</p>
    </div>
  </div>
  <div class="side-panel">
    <div class="eyebrow">THE EXPERIENCE</div>
    <h2>FEEL THE<br><span class="gradient-text">AURORA</span><br>ENERGY.</h2>
    <p>Celebrate talent. Discover creativity. Make memories that stay with you.</p>
  </div>
</div>
<footer>AURORA NIGHT 2K26 • ONE CAMPUS. COUNTLESS MOMENTS.</footer>
</section>

<!-- SCHEDULE PAGE -->
<section class="page" id="schedule">
<header>
  <div class="brand">
    <span class="brand-symbol">✦</span>
    <div class="brand-text"><span class="brand-name">AURORA</span><span class="brand-year">NIGHT 2K26</span></div>
  </div>
  <nav>
    <button onclick="showPage('home')">HOME</button>
    <button onclick="showPage('about')">ABOUT</button>
    <button class="current" onclick="showPage('schedule')">SCHEDULE</button>
    <button onclick="showPage('register')">REGISTER</button>
  </nav>
</header>

<div class="schedule-content">
  <div class="eyebrow">PLAN YOUR NIGHT</div>
  <h1 class="section-title">THE NIGHT, <span class="gradient-text">UNFOLDED.</span></h1>
  <p class="schedule-subtitle">Four moments. One unforgettable night.</p>

  <div class="schedule-list">
    <div class="schedule-row">
      <div class="schedule-number">01</div>
      <div><h3>WELCOME &amp; OPENING</h3><p>Kick off the celebration together.</p></div>
      <div class="schedule-time">7:30 PM</div>
    </div>
    <div class="schedule-row">
      <div class="schedule-number">02</div>
      <div><h3>LIVE MUSIC</h3><p>Performances that bring the energy.</p></div>
      <div class="schedule-time">8:00 PM</div>
    </div>
    <div class="schedule-row">
      <div class="schedule-number">03</div>
      <div><h3>DANCE &amp; CULTURAL SHOWS</h3><p>Celebrate talent, rhythm and creativity.</p></div>
      <div class="schedule-time">9:00 PM</div>
    </div>
    <div class="schedule-row">
      <div class="schedule-number">04</div>
      <div><h3>FINALE &amp; CLOSING</h3><p>End the night with unforgettable memories.</p></div>
      <div class="schedule-time">10:00 PM</div>
    </div>
  </div>
</div>
<footer>AURORA NIGHT 2K26 • SEE YOU THERE</footer>
</section>

<!-- REGISTRATION PAGE -->
<section class="page" id="register">
<header>
  <div class="brand">
    <span class="brand-symbol">✦</span>
    <div class="brand-text"><span class="brand-name">AURORA</span><span class="brand-year">NIGHT 2K26</span></div>
  </div>
  <nav>
    <button onclick="showPage('home')">HOME</button>
    <button onclick="showPage('about')">ABOUT</button>
    <button onclick="showPage('schedule')">SCHEDULE</button>
    <button class="current" onclick="showPage('register')">REGISTER</button>
  </nav>
</header>

<div class="eyebrow" style="margin-top:55px">YOUR NIGHT STARTS HERE</div>
<h1 class="section-title">CLAIM YOUR <span class="gradient-text">SPOT.</span></h1>
<p style="color:#aab2c8">Complete the details below to register for Aurora Night 2K26.</p>

<div class="registration-layout">
  <div class="form-panel">
    <form id="registrationForm">
      <div class="form-grid">
        <div class="field">
          <label for="fullname">FULL NAME</label>
          <input id="fullname" type="text" placeholder="Enter your full name" required>
        </div>
        <div class="field">
          <label for="email">EMAIL ADDRESS</label>
          <input id="email" type="email" placeholder="name@example.com" required>
        </div>
        <div class="field">
          <label for="phone">PHONE NUMBER</label>
          <input id="phone" type="tel" placeholder="Enter your mobile number" required>
        </div>
        <div class="field">
          <label for="department">DEPARTMENT / CLASS</label>
          <input id="department" type="text" placeholder="Enter your department or class" required>
        </div>
        <div class="field full">
          <label for="college">COLLEGE / INSTITUTION</label>
          <input id="college" type="text" placeholder="Enter your institution name" required>
        </div>
      </div>
      <p class="registration-note">Please verify your details before submitting.</p>
      <button class="primary-btn" type="submit">SUBMIT REGISTRATION →</button>
    </form>
  </div>

  <div class="info-panel">
    <div class="eyebrow">THE COUNTDOWN BEGINS</div>
    <h2>AURORA<br><span class="gradient-text">AWAITS YOU.</span></h2>
    <p>Music, performances and campus energy — all in one unforgettable night.</p>
  </div>
</div>
<footer>AURORA NIGHT 2K26 • MAKE IT UNFORGETTABLE</footer>
</section>

<!-- CONFIRMATION PAGE -->
<section class="page" id="confirmation">
<div class="confirmation-glow"></div>
<div class="confirmation-brand">✦ &nbsp; AURORA NIGHT 2K26</div>
<div class="success-circle">✓</div>
<h1>YOU'RE ON THE <span class="gradient-text">LIST!</span></h1>
<p>Your details have been entered in this demonstration.<br>No information has been sent or stored.</p>
<p>Get ready for a night full of music, energy and memories.</p>
<button class="primary-btn" onclick="showPage('home')">BACK TO HOME ↗</button>
<div class="confirmation-footer">AURORA NIGHT 2K26 • SEE YOU THERE</div>
</section>

<script>
function showPage(pageId){
  document.querySelectorAll('.page').forEach(page=>{
    page.classList.remove('active');
  });
  document.getElementById(pageId).classList.add('active');
  window.scrollTo({top:0,behavior:'smooth'});
}

document.getElementById('registrationForm').addEventListener('submit',function(event){
  event.preventDefault();
  if(this.reportValidity()){
    showPage('confirmation');
    this.reset();
  }
});
</script>

</body>
</html>
```

## OUTPUT:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/aacfc051-8359-4ec0-a150-24f95e061718" />
https://r-saran-16.github.io/Figma/

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
