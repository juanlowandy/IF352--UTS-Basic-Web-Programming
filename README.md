# IF352--UTS-Basic-Web-Programming

Group (6) Member : 
Handri Suhandi - 00000112190 
Muhammad Syafa Adha - 00000133570
Juan Christifen Lowandy - 00000117229
Aquijade Grace Paendong - 00000134176

The gameplay rules :
1. Game Over  : Kamu kalah jika salah satu dari empat status utama mencapai nol.
2. Status Terus Berkurang : Keempat status tersebut akan terus menurun seiring berjalannya waktu, jadi tetaplah aktif.
3. Aktivitas Terbatas : Pilihan aktivitas bergantung pada waktu, cuaca (hujan), dan uang yang kamu miliki.
4. Kejutan Acak : Bersiaplah untuk kejadian tak terduga yang bisa membantumu atau menyulitkanmu.

-Demo Video- 
Link Youtube : https://youtu.be/662-getdYxI

[index.html](https://github.com/user-attachments/files/22997836/index.html)
<!DOCTYPE html>
<html >
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Stardew Asep</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
    <div id="startScreen" class="container fullscreen">
    <h1>Stardew Asep</h1>
    <div class="avatar-selector">
      <button id="prevBtn">&#9664;</button>
      <img id="avatar" src="gambar/avatar1.png" alt="Avatar" />
      <button id="nextBtn">&#9654;</button>
    </div>
    <input type="text" id="playerName" placeholder="Enter your name here..." />
    <button id="startBtn">Start Exploring</button>
  </div>

    <div id="gameScreen" class="game hidden">
    <div class="top-bar">
      <div class="greeting" id="greetingText">
        Good Morning <span id="weatherDisplay">☀️ Sunny</span>
      </div>
      <div class="time-info">
        <span id="playerNameDisplay"></span> |
        <span id="gameDay">Day 1</span> |
        <span id="gameTime">06:00</span> |
        $ <span id="moneyValue">500</span>
      </div>
    </div>

    <div class="status">
      <div class="stat">Hunger <div class="progress"><div id="mealBar" class="fill"></div></div></div>
      <div class="stat">Energy <div class="progress"><div id="sleepBar" class="fill"></div></div></div>
      <div class="stat">Hygiene <div class="progress"><div id="hygieneBar" class="fill"></div></div></div>
      <div class="stat">Happiness <div class="progress"><div id="happyBar" class="fill"></div></div></div>
    </div>

    <div class="main-area">
      <div class="game-arena" id="arena">
        <div class="location" id="village" data-location="Village">Village</div>
        <div class="location" id="beach" data-location="Beach">Beach</div>
        <div class="location" id="home" data-location="Home">Home</div>
        <div class="location" id="warteg" data-location="Warteg">Warteg</div>
        <div class="location" id="lake" data-location="Lake">Lake</div>
        <div class="location" id="forest" data-location="Forest">Forest</div>
        <img id="playerAvatar" src="gambar/avatar1.png" class="player" />
      </div>

      <div class="side-panel">
        <div>
          <h3 id="locationTitle">No Location</h3>
          <div id="activityButtons" class="activity-buttons"></div>
          <div id="activityMessage" class="activity-message"></div>
        </div>
        <div class="controls">
          <button id="upMove" class="ctrl-btn"></button>
          <div class="mid-controls">
            <button id="leftMove" class="ctrl-btn"></button>
            <button id="rightMove" class="ctrl-btn"></button>
          </div>
          <button id="downMove" class="ctrl-btn"></button>
        </div>
      </div>
    </div>
  </div>

    <div id="gameOverScreen" class="container fullscreen hidden">
    <h1>GAME OVER</h1>
    <p id="gameOverReason">You have neglected your well-being.</p>
    <button id="restartBtn">Play Again</button>
  </div>

  <div id="eventModal" class="modal-backdrop hidden">
    <div class="modal-content">
      <h2 id="eventTitle">Event Title</h2>
      <p id="eventMessage">Event message goes here.</p>
      <div id="eventStatChanges" class="event-stats"></div> 
      <button id="eventOkBtn">Got it!</button>
    </div>
  </div>

  <script src="script.js"></script>
</body>
</html>

[script.js](https://github.com/user-attachments/files/22997854/script.js)
const avatars = ["gambar/avatar1.png", "gambar/avatar2.png", "gambar/avatar3.png"];
let currentIndex = 0;

const avatarImg = document.getElementById("avatar");
const prevBtn = document.getElementById("prevBtn");
const nextBtn = document.getElementById("nextBtn");
const startBtn = document.getElementById("startBtn");
const playerNameInput = document.getElementById("playerName");
const startScreen = document.getElementById("startScreen");
const gameScreen = document.getElementById("gameScreen");

const gameOverScreen = document.getElementById("gameOverScreen");
const gameOverReason = document.getElementById("gameOverReason");
const restartBtn = document.getElementById("restartBtn");

const weatherDisplay = document.getElementById("weatherDisplay");
const eventModal = document.getElementById("eventModal");
const eventTitle = document.getElementById("eventTitle");
const eventMessage = document.getElementById("eventMessage");
const eventOkBtn = document.getElementById("eventOkBtn");

let gameTimer = null;

prevBtn.addEventListener("click", () => {
  currentIndex = (currentIndex - 1 + avatars.length) % avatars.length;
  avatarImg.src = avatars[currentIndex];
});

nextBtn.addEventListener("click", () => {
  currentIndex = (currentIndex + 1) % avatars.length;
  avatarImg.src = avatars[currentIndex];
});

startBtn.addEventListener("click", () => {
  const name = playerNameInput.value.trim();
  if (name === "") {
    alert("Please enter your name!");
    return;
  }
  document.getElementById("playerAvatar").src = avatars[currentIndex];
  document.getElementById("playerNameDisplay").textContent = name;

  startScreen.classList.add("hidden");
  gameScreen.classList.remove("hidden");

  updateBars();
  changeWeather();

  if (!gameTimer) gameTimer = setInterval(updateGameTime, 1000);
});

restartBtn.addEventListener("click", () => {
  window.location.reload();
});

eventOkBtn.addEventListener("click", () => {
  eventModal.classList.add("hidden");
});

let gameMinutes = 6 * 60;
let gameDay = 1;

function updateGameTime() {
  gameMinutes += 1;

 if (gameMinutes > 0 && gameMinutes % 240 === 0) {
    changeWeather();
    triggerRandomEvent();
  }

  if (gameMinutes >= 24 * 60) {
    gameMinutes = 0;
    gameDay++;
  }

  const hours = Math.floor(gameMinutes / 60);
  const minutes = gameMinutes % 60;
  const formatted = `${String(hours).padStart(2, "0")}:${String(
    minutes
  ).padStart(2, "0")}`;
  document.getElementById("gameTime").textContent = formatted;
  document.getElementById("gameDay").textContent = `Day ${gameDay}`;
  updateGreeting(hours);

  applyPassiveDecay();

  if (currentLocation) showActivities(currentLocation);
}

function updateGreeting(hours) {
  const greetingText = document.getElementById("greetingText");
  let mainGreeting = "";
  if (hours >= 5 && hours < 12) mainGreeting = "Good Morning";
  else if (hours >= 12 && hours < 17) mainGreeting = "Good Afternoon";
  else if (hours >= 17 && hours < 21) mainGreeting = "Good Evening";
  else mainGreeting = "Good Night";
  greetingText.firstChild.textContent = mainGreeting + " ";
}

function applyPassiveDecay() {
  if (gameMinutes % 35 === 0) adjustStat("hunger", -7);
  if (gameMinutes % 70 === 0) adjustStat("energy", -3);
  if (gameMinutes % 60 === 0) adjustStat("hygiene", -5);
  if ((stats.hunger < 20 || stats.energy < 20) && gameMinutes % 30 === 0) {
    adjustStat("happy", -5);
  }
}

const weatherTypes = [
  { name: "Sunny", icon: "☀️" },
  { name: "Cloudy", icon: "☁️" },
  { name: "Rainy", icon: "🌧️" },
];
let currentWeather = "Sunny";

function changeWeather() {
  const newWeather = weatherTypes[Math.floor(Math.random() * weatherTypes.length)];
  currentWeather = newWeather.name;
  weatherDisplay.textContent = `${newWeather.icon} ${newWeather.name}`;
  if (currentLocation) {
    showActivities(currentLocation);
  }
}

const randomEvents = [
  {
    title: "Found Money!",
    message: "You found a wallet on the street with some cash. Lucky day!",
    statChanges: ["+100 Money", "+5 Happiness"],
    time: ["any"],
    effect: () => {
      adjustStat("money", 100);
      adjustStat("happy", 5);
    },
  },
  {
    title: "Stomach Ache",
    message: "Seems like the food you ate yesterday wasn't very hygienic. Your stomach feels awful.",
    statChanges: ["-15 Hygiene", "-10 Happiness"],
    time: ["any"],
    effect: () => {
      adjustStat("hygiene", -15);
      adjustStat("happy", -10);
    },
  },
  {
    title: "Greeted by a Neighbor",
    message: "A friendly neighbor greeted you in the morning. The short chat made your day brighter.",
    statChanges: ["+10 Happiness"],
    time: ["morning", "afternoon"],
    effect: () => {
      adjustStat("happy", 10);
    },
  },
  {
    title: "Work Overtime",
    message: "Suddenly, there's extra work that needs to be done. You feel very tired.",
    statChanges: ["-20 Energy", "+50 Money"],
    time: ["evening", "night"],
    effect: () => {
      adjustStat("energy", -20);
      adjustStat("money", 50);
    },
  },
];

function triggerRandomEvent() {
  if (Math.random() < 0.35) {
    const hours = Math.floor(gameMinutes / 60);
    const currentPeriod = getCurrentPeriod(hours);

    const possibleEvents = randomEvents.filter(event => 
      event.time.includes(currentPeriod) || event.time.includes("any")
    );

    if (possibleEvents.length === 0) return;
    
    const event = possibleEvents[Math.floor(Math.random() * possibleEvents.length)];
    
    const statChangesDisplay = document.getElementById("eventStatChanges");

    eventTitle.textContent = event.title;
    eventMessage.textContent = event.message;
    statChangesDisplay.innerHTML = event.statChanges.join('<br>');

    event.effect();
    eventModal.classList.remove("hidden");
  }
}

let stats = {
  hunger: 50,
  energy: 50,
  hygiene: 50,
  happy: 50,
  money: 500,
};

function updateBars() {
  document.getElementById("mealBar").style.width = stats.hunger + "%";
  document.getElementById("sleepBar").style.width = stats.energy + "%";
  document.getElementById("hygieneBar").style.width = stats.hygiene + "%";
  document.getElementById("happyBar").style.width = stats.happy + "%";
  document.getElementById("moneyValue").textContent = stats.money;
}

function adjustStat(stat, value) {
  if (gameTimer === null) return;

  if (stat === "money") {
    stats.money = Math.max(0, stats.money + value);
  } else {
    stats[stat] = Math.max(0, Math.min(100, stats[stat] + value));
  }
  updateBars();

  if (stats[stat] <= 0 && stat !== "money") {
    triggerGameOver(stat);
  }
}

function triggerGameOver(reasonStat) {
  clearInterval(gameTimer);
  gameTimer = null;

  let reasonText = "You have neglected your well-being.";
  if (reasonStat === "hunger") reasonText = "You collapsed from extreme hunger.";
  if (reasonStat === "energy") reasonText = "You fainted from extreme exhaustion.";
  if (reasonStat === "hygiene") reasonText = "You fell gravely ill due to poor hygiene.";
  if (reasonStat === "happy") reasonText = "You lost all hope and gave up.";
  gameOverReason.textContent = reasonText;

  setTimeout(() => {
    gameScreen.classList.add("hidden");
    gameOverScreen.classList.remove("hidden");
  }, 1000);
}

const locations = document.querySelectorAll(".location");
const locationTitle = document.getElementById("locationTitle");
const activityButtons = document.getElementById("activityButtons");
const msg = document.getElementById("activityMessage");

const activityEffects = {
  "Talk to Villagers": { happy: +5, hunger: -2 },
  "Shop": { happy: +3, hunger: -1 },
  "Work": { money: +100, energy: -10, hunger: -5 },
  "Help with Harvest": { money: +120, energy: -15, hunger: -10, happy: -2 },
  "Community Work": { happy: +20, hygiene: -5, hunger: -8, energy: -8 },
  "Rest at Village Hall": { energy: +10, hunger: -3, happy: +2 },
  "Swim": { hygiene: +5, happy: +5, hunger: -3 },
  "Collect Shells": { money: +50, happy: +3, hygiene: -5, energy: -5 },
  "Relax": { happy: +10, energy: +5 },
  "Play Beach Volley": { happy: +15, hunger: -8, energy: -5 },
  "Hunt for Treasure": { money: +300, energy: -25, hunger: -15, hygiene: -10 },
  "Rest": { energy: +15, hunger: -5, hygiene: -3 },
  "Clean": { hygiene: +10, happy: -2 },
  "Watch TV": { happy: +8, hunger: -2 },
  "Eat": { hunger: +40, happy: +10, hygiene: -5 },
  "Read Book": { happy: +15, energy: -5 },
  "Eat Nasi Warteg": { hunger: +20, happy: +5, money: -30 },
  "Wash Dishes": { hygiene: +8, happy: -2 },
  "Chat with Locals": { happy: +6, hunger: -3 },
  "Help the Warteg Staff": { money: +20, hunger: +5, happy: +3, energy: -5 },
  "Fish": { hunger: +10, happy: +3 },
  "Picnic": { happy: +8, hunger: +5 },
  "Row Boat": { happy: +5, hygiene: -2 },
  "Meditate by the Lake": { happy: +15, energy: +10 },
  "Feed the Swans": { money: -10, happy: +10 },
  "Explore": { happy: +10, hunger: -4, hygiene: -3 },
  "Camping": { energy: +10, happy: +8, hygiene: -5 },
  "Clean Trash": { money: +80, happy: +5, hygiene: +5, energy: -5 },
  "Forage for Berries": { hunger: +15, happy: +5, hygiene: -3 },
  "Make a Bonfire": { happy: +15, energy: +5, hygiene: -5 },
  "Rest on a Tree": { energy: +8, hunger: -2, happy: +5 },
};

const outdoorActivities = new Set([
  "Swim", "Collect Shells", "Relax", "Fish", "Picnic",
  "Row Boat", "Explore", "Camping", "Clean Trash", "Help with Harvest",
  "Play Beach Volley", "Community Work", "Hunt for Treasure",
  "Rest at Village Hall", "Meditate by the Lake", "Feed the Swans",
  "Forage for Berries", "Make a Bonfire", "Rest on a Tree",
]);

const timedActivities = {
  Village: {
    morning: ["Talk to Villagers", "Work", "Help with Harvest", "Community Work"],
    afternoon: ["Shop", "Work", "Help with Harvest", "Rest at Village Hall"],
    evening: ["Talk to Villagers", "Rest at Village Hall"],
    night: [],
  },
  Beach: {
    morning: ["Collect Shells", "Hunt for Treasure"],
    afternoon: ["Swim", "Relax", "Play Beach Volley", "Hunt for Treasure"],
    evening: ["Relax"],
    night: [],
  },
  Home: {
    morning: ["Clean", "Watch TV", "Eat"],
    afternoon: ["Watch TV", "Eat"],
    evening: ["Rest", "Watch TV", "Read Book"],
    night: ["Rest", "Read Book"],
  },
  Warteg: {
    morning: ["Eat Nasi Warteg", "Help the Warteg Staff"],
    afternoon: ["Eat Nasi Warteg", "Chat with Locals", "Help the Warteg Staff"],
    evening: ["Eat Nasi Warteg", "Chat with Locals"],
    night: [],
  },
  Lake: {
    morning: ["Fish", "Meditate by the Lake"],
    afternoon: ["Fish", "Picnic", "Feed the Swans"],
    evening: ["Row Boat", "Meditate by the Lake"],
    night: [],
  },
  Forest: {
    morning: ["Explore", "Forage for Berries"],
    afternoon: ["Camping", "Clean Trash", "Forage for Berries", "Rest on a Tree"],
    evening: ["Camping", "Make a Bonfire", "Rest on a Tree"],
    night: ["Make a Bonfire"],
  },
};

const moneyActions = {};
for (const act in activityEffects) {
  if (activityEffects[act].money) {
    moneyActions[act] =
      activityEffects[act].money > 0
        ? `You earn money from this activity (+${activityEffects[act].money})`
        : `This activity costs money (${activityEffects[act].money})`;
  }
}

function getCurrentPeriod(hours) {
  if (hours >= 5 && hours < 12) return "morning";
  if (hours >= 12 && hours < 17) return "afternoon";
  if (hours >= 17 && hours < 21) return "evening";
  return "night";
}

function showActivities(locName) {
  const hours = Math.floor(gameMinutes / 60);
  const currentPeriod = getCurrentPeriod(hours);
  const available = timedActivities[locName][currentPeriod] || [];

  activityButtons.innerHTML = "";

  if (available.length === 0) {
    const noAct = document.createElement("div");
    noAct.textContent = "No activities available at this time.";
    noAct.style.color = "gray";
    activityButtons.appendChild(noAct);
    return;
  }

  available.forEach((act) => {
    if (currentWeather === 'Rainy' && outdoorActivities.has(act)) {
        return;
    }

    const wrapper = document.createElement("div");
    wrapper.classList.add("activity-item");

    if (moneyActions[act]) {
      const info = document.createElement("span");
      info.classList.add("info-icon");
      info.textContent = "i";
      info.setAttribute("data-info", moneyActions[act]);
      wrapper.appendChild(info);
    } else {
      const spacer = document.createElement("span");
      spacer.style.width = "18px";
      wrapper.appendChild(spacer);
    }

    const btn = document.createElement("button");
    btn.textContent = act;
    btn.onclick = () => doActivity(act);

    wrapper.appendChild(btn);
    activityButtons.appendChild(wrapper);
  });
}

const player = document.getElementById("playerAvatar");
const moveButtons = {
  up: document.getElementById("upMove"),
  down: document.getElementById("downMove"),
  left: document.getElementById("leftMove"),
  right: document.getElementById("rightMove"),
};

let posX = 0;
let posY = 0;
const moveStep = 30;

function movePlayer(direction) {
  switch (direction) {
    case "left": posX -= moveStep; break;
    case "right": posX += moveStep; break;
    case "up": posY -= moveStep; break;
    case "down": posY += moveStep; break;
  }
  player.style.transform = `translate(${posX}px, ${posY}px)`;
  detectNearbyLocation();
}

Object.keys(moveButtons).forEach((dir) => {
  moveButtons[dir].addEventListener("click", () => movePlayer(dir));
});

document.addEventListener("keydown", (e) => {
  const key = e.key.toLowerCase();
  if (key === "arrowleft" || key === "a") movePlayer("left");
  if (key === "arrowright" || key === "d") movePlayer("right");
  if (key === "arrowup" || key === "w") movePlayer("up");
  if (key === "arrowdown" || key === "s") movePlayer("down");
});

let currentLocation = null;
const detectionRadius = 100;

function detectNearbyLocation() {
  let nearest = null;
  let nearestDist = Infinity;
  const playerRect = player.getBoundingClientRect();

  locations.forEach((loc) => {
    const locRect = loc.getBoundingClientRect();
    const dx = locRect.left - playerRect.left;
    const dy = locRect.top - playerRect.top;
    const dist = Math.sqrt(dx * dx + dy * dy);

    if (dist < nearestDist && dist < detectionRadius) {
      nearest = loc;
      nearestDist = dist;
    }
  });

  if (nearest && nearest.dataset.location !== currentLocation) {
    currentLocation = nearest.dataset.location;
    locationTitle.textContent = `You're at ${currentLocation}`;
    showActivities(currentLocation);
  } else if (!nearest) {
    currentLocation = null;
    locationTitle.textContent = "You're exploring...";
    activityButtons.innerHTML = "";
  }
}

function doActivity(action) {
  const effects = activityEffects[action];
  if (!effects) return;

  if (effects.money && effects.money < 0 && stats.money < Math.abs(effects.money)) {
    msg.style.display = "block";
    msg.innerHTML = "<small>Not enough money for this activity!</small>";
    setTimeout(() => (msg.style.display = "none"), 3500);
    return;
  }

  const isHungryOrSleepy = stats.hunger < 25 || stats.energy < 25;
  let happinessPrevented = false;

  for (const stat in effects) {
    if (stat === "happy" && effects[stat] > 0 && isHungryOrSleepy) {
      happinessPrevented = true;
      continue;
    }
    adjustStat(stat, effects[stat]);
  }

  msg.style.display = "block";
  let activityMsg = `You are doing: ${action}`;
  if (happinessPrevented) {
    activityMsg +=
      "<br><small>You're too hungry/sleepy to feel happy right now.</small>";
  }
  msg.innerHTML = activityMsg;
  setTimeout(() => (msg.style.display = "none"), 3500);
}

document.addEventListener('DOMContentLoaded', () => {
    updateBars();
});

[style.css](https://github.com/user-attachments/files/22997857/style.css)
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  background-color: #000;
  color: #fff;
  font-family: Arial, sans-serif;
  overflow: hidden;
  width: 100vw;
  height: 100vh;
}

.fullscreen {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  z-index: 10;
}

.container {
  background: black;
  padding: 30px;
  border-radius: 15px;
  text-align: center;
  width: 400px;
  margin: auto;
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}

.avatar-selector {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 10px;
}

.avatar-selector img {
  width: 100px;
  height: 100px;
  border-radius: 50%;
  border: 3px solid #00bfff;
}

button {
  background-color: #00bfff;
  border: none;
  color: #000;
  border-radius: 8px;
  padding: 8px 16px;
  margin: 5px;
  cursor: pointer;
  font-weight: bold;
}

button:hover {
  background-color: #00ffff;
}

.hidden {
  display: none !important;
}

.game {
  display: flex;
  flex-direction: column;
  height: 100vh;
  width: 100vw;
  padding: 20px 30px;
  background: #111;
}

.top-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 18px;
}

.status {
  display: flex;
  justify-content: space-around;
  margin: 10px 0;
  flex-wrap: wrap;
}

.stat {
  width: 20%;
  text-align: center;
  font-size: 14px;
}

.progress {
  width: 100%;
  height: 10px;
  background: #333;
  border-radius: 5px;
}

.fill {
  height: 10px;
  background: #00bfff;
  border-radius: 5px;
}

.main-area {
  flex: 1;
  display: flex;
  justify-content: space-between;
  gap: 20px;
  overflow: hidden;
}

.game-arena {
  flex: 1;
  position: relative;
  border: 2px solid #00bfff;
  border-radius: 10px;
  overflow: hidden;
  background: url("gambar/map.png") no-repeat center center;
  background-size: cover;
}

.location {
  position: absolute;
  border: 2px solid #00bfff;
  border-radius: 50%;
  width: 100px;
  height: 100px;
  display: flex;
  justify-content: center;
  align-items: center;
  color: transparent;
  font-weight: bold;
  text-align: center;
  cursor: pointer;
  transition: transform 0.3s ease, border-color 0.3s ease;
  overflow: hidden;
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}

.location::after {
  content: attr(data-location);
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  background: rgba(0, 0, 0, 0.4);
  border-radius: 50%;
  color: #fff;
  font-size: 14px;
  transition: background 0.3s ease, color 0.3s ease;
}

.location:hover {
  border-color: #00ffff;
  transform: scale(1.1);
}

.location:hover::after {
  background: rgba(0, 191, 255, 0.6);
  color: #000;
}

#village {
  top: 45%;
  left: 60%;
  background-image: url('gambar/village.png');
}
#beach {
  bottom: 10%;
  right: 25%;
  background-image: url('gambar/beach.png');
}
#home {
  top: 35%;
  left: 35%;
  background-image: url('gambar/home.png');
}
#warteg {
  top: 40%;
  right: 15%;
  background-image: url('gambar/warteg.png');
}
#lake {
  bottom: 15%;
  left: 15%;
  background-image: url('gambar/lake.png');
}
#forest {
  top: 50%;
  left: 5%;
  background-image: url('gambar/forest.png');
}

.player {
  position: absolute;
  width: 80px;
  height: 80px;
  bottom: 40px;
  left: 50%;
  transform: translate(-50%, 0);
  transition: transform 0.3s ease;
}

.side-panel {
  width: 300px;
  background: #1b1b1b;
  border-radius: 10px;
  padding: 20px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  box-shadow: 0 0 10px rgba(255,255,255,0.1);
}

.activity-buttons button {
  width: 100%;
  margin: 5px 0;
}

.activity-message {
  margin-top: 10px;
  background: yellow;
  color: #000;
  padding: 5px;
  border-radius: 5px;
  display: none;
  text-align: center;
}

.controls {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
}

.mid-controls {
  display: flex;
  gap: 50px;
}

.ctrl-btn {
  width: 60px;
  height: 60px;
  cursor: pointer;
  border: none;
  background-color: transparent;
  background-size: contain;
  background-position: center;
  background-repeat: no-repeat;
  transition: transform 0.2s ease;
}

.ctrl-btn:hover {
  transform: scale(1.1);
}

#upMove {
  background-image: url('gambar/up.png');
}
#downMove {
  background-image: url('gambar/down.png');
}
#leftMove {
  background-image: url('gambar/left.png');
}
#rightMove {
  background-image: url('gambar/right.png');
}

.activity-message {
  margin-top: 10px;
  background: yellow;
  color: #000;
  padding: 5px;
  border-radius: 5px;
  display: none;
  text-align: center;
  font-weight: bold;
}

.info-icon {
  display: inline-block;
  color: #000;
  background: yellow;
  border-radius: 50%;
  width: 18px;
  height: 18px;
  font-size: 12px;
  line-height: 18px;
  text-align: center;
  cursor: default;
  position: relative;
  font-weight: bold;
  flex-shrink: 0;
}

.info-icon:hover::after {
  content: attr(data-info);
  position: absolute;
  left: 125%;
  top: 50%;
  transform: translateY(-50%);
  background: rgba(255, 255, 0, 0.95);
  color: #000;
  padding: 10px 14px;
  border-radius: 8px;
  font-size: 14px;
  text-align: left;
  white-space: normal;
  max-width: 280px;
  word-wrap: break-word;
  z-index: 100;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.5);
}

.activity-item {
  display: flex;
  align-items: center;
  gap: 6px;
  margin-bottom: 4px;
}

#gameOverReason {
  margin: 20px 0;
  font-size: 18px;
  color: #ffdddd;
  line-height: 1.5;
}

#weatherDisplay {
  margin-left: 10px;
  font-style: italic;
  font-size: 16px;
  opacity: 0.9;
}

.modal-backdrop {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background-color: rgba(0, 0, 0, 0.7);
  z-index: 20;
  display: flex;
  justify-content: center;
  align-items: center;
}

.modal-content {
  background: #1b1b1b;
  padding: 25px 30px;
  border-radius: 15px;
  text-align: center;
  width: 90%;
  max-width: 450px;
  border: 2px solid #00bfff;
  box-shadow: 0 5px 25px rgba(0, 191, 255, 0.2);
}

.modal-content h2 {
  color: #00ffff;
  margin-bottom: 15px;
}

.modal-content p {
  margin-bottom: 25px;
  font-size: 16px;
  line-height: 1.6;
}

.event-stats {
  margin: 15px 0;
  padding: 10px;
  background-color: rgba(255, 255, 255, 0.1);
  border-radius: 8px;
  font-weight: bold;
  line-height: 1.8;
}

@media (max-width: 768px) {
  .container {
    width: 90vw;
  }
  .main-area {
    flex-direction: column;
    gap: 10px;
  }
  .side-panel {
    width: 100%;
    height: 280px;
    flex-shrink: 0;
    padding: 15px;
  }
  .status {
    justify-content: space-between;
  }
  .stat {
    width: 48%;
    margin-bottom: 10px;
  }
  .ctrl-btn {
    width: 50px;
    height: 50px;
  }
  .mid-controls {
    gap: 40px;
  }
}
