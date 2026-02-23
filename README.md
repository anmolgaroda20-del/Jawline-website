# Jawline-website
It is Website for those who wants to make jaw but other plateform created money for that
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Jawline Exercise Pro</title>

<style>
:root {
    --primary: #2563eb;
    --dark: #0f172a;
    --light: #f1f5f9;
}

body {
    font-family: system-ui, Arial;
    margin: 0;
    background: linear-gradient(135deg, #e0f2fe, #f8fafc);
    color: var(--dark);
}

header {
    background: var(--dark);
    color: white;
    padding: 20px;
    text-align: center;
    animation: fadeIn 1s ease-in;
}

.container {
    max-width: 900px;
    margin: auto;
    padding: 20px;
}

.card {
    background: white;
    padding: 20px;
    margin: 15px 0;
    border-radius: 12px;
    box-shadow: 0 5px 15px rgba(0,0,0,0.1);
    animation: slideUp 0.6s ease;
}

button {
    background: var(--primary);
    color: white;
    border: none;
    padding: 12px 20px;
    border-radius: 8px;
    font-size: 16px;
    cursor: pointer;
    margin: 5px;
}

button:hover {
    transform: scale(1.05);
}

.progress {
    background: #e5e7eb;
    border-radius: 10px;
    overflow: hidden;
    height: 20px;
}

.progress-bar {
    background: var(--primary);
    height: 100%;
    width: 0%;
    transition: width 0.5s;
}

@keyframes fadeIn {
    from {opacity:0}
    to {opacity:1}
}

@keyframes slideUp {
    from {
        opacity:0;
        transform: translateY(20px);
    }
    to {
        opacity:1;
        transform: translateY(0);
    }
}

/* Mobile responsive */
@media (max-width:600px) {
    .container {
        padding: 10px;
    }
}
</style>
</head>
<body>

<header>
<h1>Jawline Exercise Pro</h1>
<p>Build consistency. Track progress. Improve discipline.</p>
</header>

<div class="container">

<div class="card">
<h2>Exercises</h2>
<ul>
<li>Chin lifts – 10 reps</li>
<li>Jaw clenches – 10 reps</li>
<li>Neck stretch – 10 reps</li>
<li>Mewing hold – 30 seconds</li>
</ul>
</div>

<div class="card">
<h2>Timer</h2>
<p id="timer">30</p>
<button onclick="startTimer()">Start Timer</button>
<button onclick="resetTimer()">Reset</button>
</div>

<div class="card">
<h2>Workout Progress</h2>
<div class="progress">
<div class="progress-bar" id="progressBar"></div>
</div>
<p id="progressText">0 workouts completed</p>
<button onclick="completeWorkout()">Mark Complete</button>
<button onclick="resetProgress()">Reset Progress</button>
</div>

</div>

<script>
let time = 30;
let timerRunning = false;
let interval;

function startTimer() {
    if(timerRunning) return;
    timerRunning = true;

    interval = setInterval(() => {
        time--;
        document.getElementById("timer").textContent = time;

        if(time <= 0) {
            clearInterval(interval);
            alert("Exercise complete!");
            timerRunning = false;
        }
    }, 1000);
}

function resetTimer() {
    clearInterval(interval);
    time = 30;
    timerRunning = false;
    document.getElementById("timer").textContent = time;
}

let progress = localStorage.getItem("jawProgress") || 0;

function updateUI() {
    document.getElementById("progressText").textContent =
        progress + " workouts completed";

    let percent = Math.min(progress * 10, 100);
    document.getElementById("progressBar").style.width =
        percent + "%";
}

function completeWorkout() {
    progress++;
    localStorage.setItem("jawProgress", progress);
    updateUI();
}

function resetProgress() {
    progress = 0;
    localStorage.setItem("jawProgress", progress);
    updateUI();
}

updateUI();
</script>

</body>
</html>
