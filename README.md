# Training
A comprehensive training repository containing practical exercises, assignments, projects, and notes on HTML, CSS, JavaScript, Python, networking, operating systems, and other core engineering concepts developed during technical training.
<!DOCTYPE html>
<html lang="en">
<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>History of Computers</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Poppins',sans-serif;
scroll-behavior:smooth;
}

body{

background:#050816;
color:white;
overflow-x:hidden;

}

/* Animated Background */

body::before{

content:"";
position:fixed;
width:300%;
height:300%;
background:
radial-gradient(circle,#00f7ff33 2px,transparent 2px);
background-size:60px 60px;
animation:move 30s linear infinite;
z-index:-2;

}

@keyframes move{

from{transform:translate(0,0);}
to{transform:translate(-200px,-200px);}

}

/* Navigation */

nav{

display:flex;
justify-content:space-between;
padding:20px 8%;
background:#0a1026;
position:sticky;
top:0;
z-index:999;

}

nav h2{

color:#00eaff;

}

nav ul{

display:flex;
gap:25px;
list-style:none;

}

nav a{

color:white;
text-decoration:none;
transition:.4s;

}

nav a:hover{

color:#00eaff;

}

/* Hero */

.hero{

height:100vh;
display:flex;
justify-content:center;
align-items:center;
flex-direction:column;
text-align:center;
padding:20px;

}

.hero h1{

font-size:65px;
color:#00eaff;

}

.hero span{

color:white;

}

.hero p{

margin-top:20px;
max-width:850px;
line-height:1.8;
font-size:20px;

}

button{

margin-top:30px;
padding:15px 40px;
border:none;
background:#00eaff;
font-size:18px;
border-radius:40px;
cursor:pointer;
transition:.5s;

}

button:hover{

transform:scale(1.1);
box-shadow:0 0 25px cyan;

}

/* Section */

section{

padding:80px 10%;

}

.title{

text-align:center;
font-size:42px;
margin-bottom:50px;
color:#00eaff;

}

/* Cards */

.container{

display:grid;
grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
gap:35px;

}

.card{

background:#101b3d;
border-radius:20px;
overflow:hidden;
transition:.5s;

}

.card:hover{

transform:translateY(-15px);
box-shadow:0 0 25px cyan;

}

.card img{

width:100%;
height:250px;
object-fit:cover;

}

.card h2{

padding:15px;
color:#00eaff;

}

.card p{

padding:0 15px 25px;
line-height:1.8;

}

/* Timeline */

.timeline{

border-left:4px solid cyan;
margin-left:20px;
padding-left:30px;

}

.event{

margin-bottom:50px;

}

.event h2{

color:#00eaff;

}

.event p{

margin-top:10px;
line-height:1.8;

}

/* Facts */

.facts{

display:grid;
grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
gap:30px;

}

.fact{

background:#101b3d;
padding:30px;
text-align:center;
border-radius:15px;
transition:.5s;

}

.fact:hover{

transform:scale(1.07);

}

.fact h1{

font-size:55px;
color:#00eaff;

}

/* Footer */

footer{

background:#081021;
padding:30px;
text-align:center;
margin-top:60px;

}

footer p{

color:#aaa;

}

</style>

</head>

<body>

<nav>

<h2>💻 Computer History</h2>

<ul>

<li><a href="#">Home</a></li>

<li><a href="#history">History</a></li>

<li><a href="#timeline">Timeline</a></li>

<li><a href="#facts">Facts</a></li>

</ul>

</nav>

<div class="hero">

<h1>The <span>History</span> of Computers</h1>

<p>

From room-sized calculating machines to today's powerful Artificial Intelligence,
computers have transformed the way humanity lives, learns, communicates, and innovates.
Explore the fascinating journey of technology through time.

</p>

<button onclick="document.getElementById('history').scrollIntoView();">

Explore History

</button>

</div>

<section id="history">

<h1 class="title">Evolution of Computers</h1>

<div class="container">

<div class="card">

<img src="https://upload.wikimedia.org/wikipedia/commons/7/76/ENIAC-changing_a_tube.jpg">

<h2>First Generation (1940–1956)</h2>

<p>

The first generation of computers used vacuum tubes for processing.
Machines like ENIAC occupied entire rooms, generated enormous heat,
and consumed huge amounts of electricity.

</p>

</div>

<div class="card">

<img src="https://upload.wikimedia.org/wikipedia/commons/3/3a/IBM_1401_Data_Processing_System.jpg">

<h2>Second Generation (1956–1963)</h2>

<p>

Vacuum tubes were replaced by transistors, making computers smaller,
faster, cheaper, and more reliable than ever before.

</p>

</div>

<div class="card">

<img src="https://upload.wikimedia.org/wikipedia/commons/4/49/Intel_C4004.jpg">

<h2>Third Generation (1964–1971)</h2>

<p>

Integrated Circuits (ICs) replaced transistors,
allowing thousands of electronic components to fit onto a single chip.

</p>

</div>

<div class="card">

<img src="https://upload.wikimedia.org/wikipedia/commons/0/03/IBM_PC_5150.jpg">

<h2>Fourth Generation (1971–Present)</h2>

<p>

Microprocessors revolutionized computing.
Personal computers became affordable and accessible,
bringing technology into homes, schools, and offices.

</p>

</div>

<div class="card">

<img src="https://upload.wikimedia.org/wikipedia/commons/2/24/OpenAI_Logo.svg">

<h2>Fifth Generation (Present & Future)</h2>

<p>

Artificial Intelligence, Robotics,
Quantum Computing,
Machine Learning,
and Natural Language Processing
are shaping the future of intelligent computing.

</p>

</div>

</div>

</section>

<section id="timeline">

<h1 class="title">Computer Timeline</h1>

<div class="timeline">

<div class="event">

<h2>1822 - Charles Babbage</h2>

<p>

Designed the Difference Engine,
considered the first concept of a mechanical computer.

</p>

</div>

<div class="event">

<h2>1936 - Alan Turing</h2>

<p>

Introduced the theoretical Turing Machine,
forming the foundation of modern computer science.

</p>

</div>

<div class="event">

<h2>1946 - ENIAC</h2>

<p>

The world's first general-purpose electronic computer
was unveiled in the United States.

</p>

</div>

<div class="event">

<h2>1971 - Intel 4004</h2>

<p>

Intel introduced the first commercial microprocessor,
changing computing forever.

</p>

</div>

<div class="event">

<h2>1981 - IBM PC</h2>

<p>

IBM launched the Personal Computer,
bringing computers into millions of homes.

</p>

</div>

<div class="event">

<h2>1991 - World Wide Web</h2>

<p>

The Web became publicly available,
revolutionizing communication and information sharing.

</p>

</div>

<div class="event">

<h2>2020s - Artificial Intelligence</h2>

<p>

Modern computers now use AI, machine learning,
cloud computing, and quantum technologies.

</p>

</div>

</div>

</section>

<section id="facts">

<h1 class="title">Amazing Computer Facts</h1>

<div class="facts">

<div class="fact">

<h1>5</h1>

<p>Computer Generations</p>

</div>

<div class="fact">

<h1>1946</h1>

<p>ENIAC Introduced</p>

</div>

<div class="fact">

<h1>1971</h1>

<p>Microprocessor Invented</p>

</div>

<div class="fact">

<h1>AI</h1>

<p>Future of Computing</p>

</div>

</div>

</section>

<footer>

<h2 style="color:#00eaff;">History of Computers</h2>

<p>

"The story of computers is the story of human imagination—
transforming dreams into digital reality."

</p>

<br>

<p>

Created using HTML & CSS ❤️

</p>

</footer>

</body>
</html>
