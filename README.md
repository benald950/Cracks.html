# Cracks.html

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>The Cracks Beneath</title>
<style>
html,body{
margin:0;padding:0;
background:#000;
color:#eee;
font-family:"Courier New",monospace;
height:100%;overflow:hidden;
}
#game{
max-width:700px;
margin:40px auto;
padding:20px;
background:rgba(10,10,10,0.85);
border:1px solid #400;
box-shadow:0 0 25px #600;
}
#story{
min-height:280px;
white-space:pre-line;
line-height:1.5em;
}
button{
margin:5px;
padding:10px 18px;
background:#222;
color:#eee;
border:1px solid #555;
cursor:pointer;
font-family:inherit;
}
button:hover{background:#400;}
#stats{margin-top:10px;color:#999;}
.flash{
animation:flash 0.25s alternate 3;
}
@keyframes flash{
from{background:#000;}
to{background:#900;}
}
</style>
</head>
<body>
<div id="game">
<div id="story"></div>
<div id="choices"></div>
<div id="stats"></div>
</div>

<script>
const storyEl=document.getElementById("story");
const choicesEl=document.getElementById("choices");
const statsEl=document.getElementById("stats");

let state={
stamina:100,
garlic:3,
khain:100,
dizzy:false,
scene:0,
forest:true
};

function show(text){
storyEl.textContent=text;
}

function updateStats(){
statsEl.textContent=`Stamina: ${state.stamina} | Garlic: ${state.garlic} | Khain's Presence: ${state.khain}`;
}

function setChoices(opts){
choicesEl.innerHTML="";
opts.forEach(o=>{
const b=document.createElement("button");
b.textContent=o.label;
b.onclick=o.fn;
choicesEl.appendChild(b);
});
}

function flash(){
document.body.classList.add("flash");
setTimeout(()=>document.body.classList.remove("flash"),600);
}

function intro(){
show("THE CRACKS BENEATH\n\nYou are Alex, searching for the children and townsfolk who vanished near the mines.\nDusk settles over the forest as the wind sighs through the trees...");
setChoices([{label:"Enter the forest",fn:forest1}]);
updateStats();
}

function forest1(){
show("You move through the dark forest. Branches claw at your coat.\nSomewhere behind you, a heavy footfall echoes once... twice...");
setChoices([
{label:"Keep walking",fn:forest2},
{label:"Shine flashlight behind you",fn:forestLook}
]);
}

function forestLook(){
flash();
show("Your light catches a pair of dim orange eyes between the trunks. They blink—and vanish.\nThe ground vibrates faintly.");
state.stamina-=5;
setChoices([{label:"Hurry toward the mine lights",fn:mineIntro}]);
updateStats();
}

function forest2(){
if(Math.random()<0.5){
flash();
show("A shadow crosses your path. The trees groan as the earth shifts.\nYou break into a run and spot the mine entrance ahead.");
}else{
show("Only silence. The forest seems to hold its breath.\nYou soon see the rusted gate of the mine.");
}
setChoices([{label:"Enter the mine",fn:mineIntro}]);
}

function mineIntro(){
state.forest=false;
show("You step into the abandoned mine.\nAir thick with dust. Every few moments a tremor rolls through the tunnels.\nThey called him Khain...");
setChoices([{label:"Continue",fn:turn}]);
updateStats();
}

function turn(){
if(state.khain<=0){escape();}
else if(state.stamina<=0){gameOver();}
else{
khainJump();
if(state.dizzy){
show("The world spins. You’re dizzy from Khain’s shockwave—unable to move.");
state.dizzy=false;
state.stamina-=20;
if(state.stamina<=0){gameOver();return;}
setChoices([{label:"Regain your footing",fn:turn}]);
updateStats();
return;
}
show("Dust falls from the ceiling. You feel Khain’s presence nearby.\nWhat will you do?");
setChoices([
{label:"Run",fn:runAct},
{label:"Hide",fn:hideAct},
{label:"Attack",fn:attackAct},
{label:"Use Garlic",fn:garlicAct}
]);
updateStats();
}
}

function khainJump(){
if(Math.random()<0.3){
flash();
if(Math.random()<0.5){
show("A thunderous jump shakes the mine!\nCracks race along the floor—you’re caught in the radius!");
state.dizzy=true;
}else{
show("A deep THUD echoes somewhere ahead… Khain has moved closer.");
}
}
}

function runAct(){
state.stamina-=15;
if(state.stamina<=0){gameOver();return;}
show("You sprint through a narrow shaft, stones raining down behind you.");
setChoices([{label:"Keep moving",fn:turn}]);
updateStats();
}

function hideAct(){
state.stamina-=5;
if(Math.random()<0.4){
flash();
show("You duck behind an old cart. It collapses as Khain passes—barely missing you.");
}else{
show("You hold your breath. His heavy steps fade away.");
}
setChoices([{label:"Emerge",fn:turn}]);
updateStats();
}

function attackAct(){
state.stamina-=10;
flash();
if(Math.random()<0.5){
show("You swing a rusted pipe; sparks fly as it strikes the rock.\nKhain growls from the shadows and withdraws.");
}else{
show("The recoil jars your arm; pain shoots through you.");
state.stamina-=10;
}
setChoices([{label:"Continue",fn:turn}]);
updateStats();
}

function garlicAct(){
if(state.garlic<=0){
show("You reach for more garlic—but the pouch is empty!");
setChoices([{label:"Continue",fn:turn}]);
return;
}
state.garlic--;
flash();
const dmg=Math.floor(15+Math.random()*20);
state.khain-=dmg;
show(`You brandish the garlic. A scream reverberates through the tunnels!\nKhain recoils, taking ${dmg} damage.`);
if(state.khain<=0){escape();}
else setChoices([{label:"Continue",fn:turn}]);
updateStats();
}

function escape(){
flash();
show("Light seeps through a fissure. You run, lungs burning, until the forest air hits your face.\nBehind you, the mine groans and collapses.\nYou made it out alive—Khain is buried beneath the earth.");
setChoices([{label:"Play again",fn:reset}]);
updateStats();
}

function gameOver(){
flash();
show("You collapse as darkness closes in.\nSomewhere below, a low laugh rumbles through the tunnels.\nYou are never seen again.");
setChoices([{label:"Try again",fn:reset}]);
updateStats();
}

function reset(){
state={stamina:100,garlic:3,khain:100,dizzy:false,scene:0,forest:true};
intro();
}

intro();
</script>
</body>
</html>
