<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SAFE CAMPUS | Prepared Today, Safer Tomorrow</title>
<style>

.card,
.step,
.hero-box,
.quiz,
.panel,
.contact {
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}


.card:hover,
.step:hover,
.hero-box:hover,
.quiz:hover,
.panel:hover,
.contact:hover {
    transform: translateY(-8px);
    box-shadow: 0 15px 30px rgba(0, 0, 0, 0.15);
}

:root
     {
  --navy:#102a43;--blue:#1769aa;--sky:#eaf5ff;--green:#16835d;--yellow:#ffd45c;--text:#253746;--muted:#647789}
*   {box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;font-family:Arial,Helvetica,sans-serif;background:#f5f9fc;color:var(--text)
      ;line-height:1.6}
header
        {background:var(--navy);color:white;position:sticky;top:0;z-index:10;box-shadow:0 4px 15px #0002
      }
.nav {max-width:1150px;margin:auto;padding:14px 22px;display:flex;align-items:center;justify-content:space-between;gap:16px;flex-wrap:wrap}

.logo
     {font-size:1.2rem;font-weight:900;letter-spacing:1px}.logo span{color:var(--yellow)}
nav  {display:flex;gap:5px;flex-wrap:wrap}

  nav a
       {color:#eaf5ff;text-decoration:none;padding:8px 11px;border-radius:9px;font-size:.9rem}
	   
	   nav a:hover  {background:#ffffff20}
	   
.menu  
       {display:none;background:transparent;color:white;border:1px solid #ffffff55;padding:8px;border-radius:8px}
	   
.hero {
    background:
        linear-gradient(rgba(16, 42, 67, 0.55), rgba(16, 42, 67, 0.65)),
        url("SCHOOL.png");

    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;

    color: white;
    padding: 100px 22px;
    min-height: 500px;
}


.hero-inner  
 {max-width:1100px;margin:auto;display:grid;grid-template-columns:1.4fr .7fr;gap:35px;align-items:center}
 
.kicker 
   {font-size:.85rem;font-weight:bold;letter-spacing:2px;text-transform:uppercase;color:var(--yellow)}
h1  
  {font-size:clamp(2.5rem,6vw,4.5rem);line-height:1.08;margin:14px 0}
   
.hero p
    {font-size:1.1rem;max-width:650px;color:#eaf5ff}
.btn{display:inline-block;border:0;border-radius:10px;padding:12px 17px;background:var(--yellow);color:#18334a;font-weight:bold;text-decoration:none;cursor:pointer;margin:7px 7px 0 0}

.btn.alt {background:#ffffff18;color:white;border:1px solid #ffffff70}

.hero-box {background:#ffffff15;border:1px solid #ffffff40;border-radius:22px;padding:28px;text-align:center}

.hero-box .emoji {font-size:4rem}

.wrap {max-width:1100px;margin:auto;padding:55px 22px}
.heading 
{margin-bottom:25px}

 .heading .kicker
          {color:var(--blue)}
  h2
		  {font-size:2rem;line-height:1.2;color:var(--navy);margin:8px 0}
		  
.grid    {display:grid;grid-template-columns:repeat(3,1fr);gap:18px}

 .card   {background:white;border:1px solid #e3edf5;border-radius:17px;padding:23px;box-shadow:0 10px 25px #102a4310}
 
  .card .emoji {font-size:2rem}
  
   .card h3 {color:var(--navy);margin:8px 0}
   
   .card p {color:var(--muted);margin:0}
   
.note {background:var(--sky);border-left:5px solid var(--blue);padding:17px 20px;border-radius:10px;margin-top:22px}

.light
      {background:#eaf3fa;border-radius:22px}
.tabs {display:flex;gap:9px;flex-wrap:wrap;margin:20px 0}

.tab  {border:1px solid #c7d9e8;background:white;color:var(--navy);padding:10px 15px;border-radius:10px;cursor:pointer;font-weight:bold}

.tab.active  
      {background:var(--blue);color:white}
.panel  
      {background:white;padding:25px;border-radius:16px;box-shadow:0 10px 25px #102a4310;min-height:170px}
	  
	  .panel li
	         {margin:9px 0}
.steps    
  {display:grid;grid-template-columns:repeat(3,1fr);gap:15px}
  
   .step  {background:white;padding:22px;border-radius:15px;border-top:4px solid var(--green);box-shadow:0 10px 25px #102a4310}
    .step strong
	    {color:var(--green)}
.quiz  {background:white;border-radius:17px;padding:25px;max-width:750px;box-shadow:0 10px 25px #102a4310}

.question  {font-weight:bold;font-size:1.15rem;margin:12px 0}

.answers
      {display:grid;gap:10px}
.answer{padding:12px 15px;text-align:left;border:1px solid #d8e5ef;border-radius:10px;background:#f5f9fc;cursor:pointer}

.answer:hover   
     {border-color:var(--blue)}
	 
	 .answer.correct  
	   {background:#e5f7ee;border-color:var(--green)}
	   
	    .answer.wrong
		{background:#fff0ed;border-color:#d65b45}
		.feedback
		{font-weight:bold;margin-top:13px}
		
		 .quiz-foot {display:flex;justify-content:space-between;align-items:center;margin-top:18px;gap:10px}
		 
.contact

 {background:#e8f6ef;padding:23px;border-radius:15px}
 
 footer
       {background:var(--navy);color:#dceaf5;text-align:center;padding:30px
	   z
	   footer b{color:var(--yellow)}
	   
@media(max-width:800px)

{.hero-inner{grid-template-columns:1fr}

.grid
      {grid-template-columns:1fr 1fr}
	  .steps
	  
	    {grid-template-columns:1fr}
		
		.menu  {display:block}
		
		nav
		   {display:none;width:100%}
		   
		   nav.show {display:flex}
		   
		   .nav  {align-items:flex-start}
		   
@media

(max-width:550px){.grid{grid-template-columns:1fr}.wrap{padding:42px 17px}

-.hero {padding:50px 17px}

</style>
</head>
<body>
<header><div class="nav">

 <div class="logo">🛡️ SCHOOL SAFETY <span>& DRILLS</span></div>
 
<button class="menu" id="menu">☰ Menu</button>

<nav id="navigation"><a href="#home">Home</a><a href="#guides">Safety Guides</a><a href="#drills">Drills</a><a href="Z.html">🌎 Earthquake Drill Steps</a><a href="Fire.html">🔥 Fire Drill Steps</a><a href="#steps">Before / During / After</a><a href="#quiz">Quiz</a><a href="#help">Contact / Help</a>


</nav>
</div></header>

<section class="hero" id="home"><div class="hero-inner">

<div><div class="kicker">Students’ Safety & Emergency Drills</div>

<h1>Prepared Today,<br>Safer Tomorrow.</h1>

<p>Your student-friendly guide to school safety, emergency preparedness, and proper drill procedures.</p>

<a class="btn" href="#guides">LEARN SAFETY →</a><a class="btn alt" href="#drills">EXPLORE DRILLS</a></div>

<div class="hero-box"><div class="emoji">🏫</div><h2 style="color:white">Know what to do.</h2><p>Stay calm. Follow instructions. Stay safe.</p></div>

</div></section>


<section class="wrap" id="guides"><div class="heading"><div class="kicker">01 · Safety Guides</div><h2>Small actions help keep everyone safe.</h2><p>Remember these basic school safety reminders.</p></div>

<div class="grid">

<div class="card"><div class="emoji">👀</div><h3>Be Aware</h3><p>Notice your surroundings and report unsafe areas or hazards to a teacher or school staff member.</p></div>

<div class="card"><div class="emoji">🚶</div><h3>Move Safely</h3><p>Walk, do not run, in hallways and stairways. Keep pathways clear and avoid pushing.</p></div>

<div class="card"><div class="emoji">👂</div>
<h3>Follow Instructions</h3>
<p>Listen to teachers and school announcements. Stay with your class when directed.</p></div>

</div><div class="note">
<b>Safety reminder:</b> Keep calm, cooperate, and help maintain a safe environment for everyone.</div></section>


<section class="wrap light" id="drills">
<div class="heading">
<div class="kicker">02 · Emergency Drills</div>
<h2>Practice makes preparedness.</h2><p>Select a drill to see its basic reminders. Always follow your school's official procedures.</p></div>

<div class="tabs"><button class="tab active" data-type="fire">🔥 Fire Drill</button><button class="tab" data-type="quake">🌎 Earthquake Drill</button><button class="tab" data-type="evac">🚪 Evacuation</button></div>
<div class="panel" id="drillInfo" aria-live="polite"><h3>🔥 Fire Drill</h3>



<ul><li>Stay calm and listen for the alarm and instructions.</li><li>Leave using the designated safe route.</li><li>Walk calmly; do not push or return for belongings.</li><li>Proceed to your assigned assembly area and wait for instructions.</li></ul></div></section>


<section class="wrap" id="Photo and Video">


<section class="wrap" id="steps"><div class="heading"><div class="kicker">03 · Step-by-Step</div><h2>Before, during, and after a drill</h2><p>Know your role at every stage.</p></div>
<div class="steps">
<div class="step"><strong>🟢 BEFORE</strong><h3>Be Prepared</h3><ul><li>Know your exits and assembly area.</li><li>Understand your teacher's instructions.</li><li>Participate attentively in orientations.</li></ul></div>
<div class="step"><strong>🟡 DURING</strong><h3>Stay Calm</h3><ul><li>Listen for the signal.</li><li>Follow the designated procedure.</li><li>Move calmly and cooperate.</li></ul></div>
<div class="step"><strong>🔵 AFTER</strong><h3>Check & Learn</h3><ul><li>Stay with your class at the assembly area.</li><li>Wait for the all-clear or teacher's instruction.</li><li>Review what went well and what to improve.</li></ul></div>
</div></section>

<section class="wrap light" id="quiz"><div class="heading"><div class="kicker">04 · Quiz / Check</div><h2>Test what you learned!</h2><p>Answer these short review questions.</p></div>
<div class="quiz"><div id="progress">Question 1 of 4</div><div class="question" id="question"></div><div class="answers" id="answers"></div><div class="feedback" id="feedback" aria-live="polite"></div><div class="quiz-foot"><span id="score">Score: 0</span><button class="btn" id="next" disabled>Next question →</button></div></div></section>

<section class="wrap" id="help"><div class="heading"><div class="kicker">05 · Contact / Help</div><h2>Need help or more information?</h2><p>Use school-approved contacts and follow your school's emergency communication system.</p></div>
<div class="contact"><h3>🏫 Ask a trusted school adult</h3><p>For safety concerns or questions about drill routes, approach your teacher, adviser, school safety coordinator, or authorized school staff.</p><p><b>Emergency contacts:</b> Add your school's verified and approved contact numbers here before publishing.</p><small>This educational website is not an emergency hotline. In an actual emergency, alert school personnel immediately and follow official instructions.</small></div></section>
<footer><b>SAFE CAMPUS</b><br>Prepared Today, Safer Tomorrow.<br><small>An educational website · Students’ Safety and Emergency Drills</small></footer>

<script>
document.getElementById('menu').onclick=()=>document.getElementById('navigation').classList.toggle('show');
document.querySelectorAll('#navigation a').forEach(a=>a.onclick=()=>document.getElementById('navigation').classList.remove('show'));
const drills={
fire:['🔥 Fire Drill',['Stay calm and listen for the alarm and instructions.','Leave using the designated safe route.','Walk calmly; do not push or return for belongings.','Proceed to your assigned assembly area and wait for instructions.']],
quake:['🌎 Earthquake Drill',['When shaking starts, Drop, Cover, and Hold On.','Protect your head and neck and stay away from windows.','When shaking stops, follow your teacher’s instructions.','Evacuate carefully if directed and go to your assigned assembly area.']],
evac:['🚪 Evacuation Drill',['Listen for the signal and instructions.','Use the designated evacuation route; do not use elevators.','Walk in an orderly line and keep exits clear.','Go to the assembly area and remain with your group.']]
};
document.querySelectorAll('[data-type]').forEach(b=>b.onclick=()=>{document.querySelectorAll('.tab').forEach(x=>x.classList.remove('active'));b.classList.add('active');let d=drills[b.dataset.type];document.getElementById('drillInfo').innerHTML='<h3>'+d[0]+'</h3><ul>'+d[1].map(x=>'<li>'+x+'</li>').join('')+'</ul>'});

const qs = [
['What should you do when a drill begins?',
['Run to the exit','Stay calm and listen to instructions','Go back for your bag'],
1,'Correct! Calmly follow the signal and your teacher’s instructions.'],

['During an earthquake, what action is commonly taught?',
['Drop, Cover, and Hold On','Stand beside a window','Run outside while shaking'],
0,'Correct! Drop, Cover, and Hold On while shaking.'],

['Where should you go after evacuating?',
['Anywhere outside','The assigned assembly area','Back inside immediately'],
1,'Correct! Go to your assigned assembly area and wait.'],

['What should you do after a drill?',
['Leave your group','Wait for the all-clear and follow directions','Return without permission'],
1,'Correct! Stay with your group until school personnel give instructions.'],

['What should you do before an emergency drill?',
['Ignore the orientation','Know the exits and assembly area','Leave your classroom'],
1,'Correct! Know your exits and assembly area.'],

['What should students do during evacuation?',
['Push classmates','Run quickly','Walk calmly and avoid pushing'],
2,'Correct! Walk calmly and avoid pushing.'],

['Who should you approach for school safety concerns?',
['A trusted teacher or school staff','A stranger','Nobody'],
0,'Correct! Report safety concerns to school personnel.'],

['Why are emergency drills important?',
['They waste time','They help students prepare for emergencies','They are only for teachers'],
1,'Correct! Drills help students become prepared.'],

['What should you do if you notice an unsafe area?',
['Ignore it','Report it to school staff','Play around it'],
1,'Correct! Report hazards to authorized school personnel.'],

['What is the slogan of SSD?',
['Safety First, Always','Prepared Today, Safer Tomorrow','Learn Today, Lead Tomorrow'],
1,'Correct! Prepared Today, Safer Tomorrow.']
];

let index=0,total=0,done=false;
const q=document.getElementById('question'),answers=document.getElementById('answers'),feedback=document.getElementById('feedback'),next=document.getElementById('next');
function render(){done=false;feedback.textContent='';next.disabled=true;document.getElementById('progress').textContent=`Question ${index+1} of ${qs.length}`;document.getElementById('score').textContent='Score: '+total;q.textContent=qs[index][0];answers.innerHTML='';qs[index][1].forEach((v,i)=>{let btn=document.createElement('button');btn.className='answer';btn.textContent=v;btn.onclick=()=>select(i,btn);answers.appendChild(btn)});next.textContent=index===qs.length-1?'See result →':'Next question →'}
function select(i,btn){if(done)return;done=true;let item=qs[index];[...answers.children].forEach((a,j)=>{a.disabled=true;if(j===item[2])a.classList.add('correct')});if(i===item[2]){total++;feedback.style.color='#16835d';feedback.textContent=item[3]}else{btn.classList.add('wrong');feedback.style.color='#b54732';feedback.textContent='Not quite. '+item[3]}document.getElementById('score').textContent='Score: '+total;next.disabled=false}
next.onclick=()=>{if(index<qs.length-1){index++;render()}else{q.textContent=`You scored ${total} out of ${qs.length}!`;answers.innerHTML='';feedback.textContent=total===qs.length?'Excellent! Keep practicing safe habits.':'Good effort! Review the safety guides and try again.';next.textContent='Try again ↻';next.disabled=false;next.onclick=()=>{index=0;total=0;render();next.onclick=advance}}};
function advance(){if(index<qs.length-1){index++;render()}else{index=0;total=0;render()}}
render();
</script>
</body></html>
