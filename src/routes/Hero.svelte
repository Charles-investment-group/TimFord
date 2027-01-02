<script>
import power_icon from "$lib/assets/lightning-svgrepo-com.svg";
import {onMount} from "svelte";

let text = $state("");
const words = [
"Chloe Builds", 
"Create",
"Discover"
];

onMount(()=>{
let timer = null;
let cancelled = false;
let deleting = false;

const sleep = (ms)=> new Promise((resolve) => {
timer = setTimeout(resolve, ms); 
});

async function type_text() {
while (!cancelled) {
for (const word of words) {
for (let i = 1; i <= word.length; i++ ) {
if (cancelled) return;
    text = word.slice(0,i);
    await sleep(120);
}

if (cancelled) return;
await sleep(2000);

for (let i = word.length - 1; i >= 0; i--) {
          if (cancelled) return;
          text = word.slice(0, i);
          await sleep(70);
        }

        if (cancelled) return;
        await sleep(200);

}
}
}

type_text();

return () => {
cancelled = true;
clearTimeout(timer)
};
});


function get_color() {
let num = Math.random()
if (num <= 0.1 ) return "#004170";
if (num <= 0.3)  return "#309490";
if (num <= 0.5)  return "#00C0A3";
if (num <= 0.7 ) return "#ADC3B4";
if (num <= 0.9)  return "#8CFFBB";
return "lightgreen";
}

function color_switcher(event) {
const target = event.target;
target.style.backgroundColor = get_color();
target.style.scale = Math.random();
setTimeout(()=>{
target.style.backgroundColor = "";
target.style.scale = 1;
},500); 
}



$effect(()=>{
let boxes = document.querySelectorAll(".grid_box");
const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));
async function random_box_color() {
while (true) {
let num = Math.floor(Math.random() * boxes.length);
const box = boxes[num];
box.style.backgroundColor = get_color();
setTimeout(()=>{
box.style.backgroundColor = "";
},1000);
await sleep(10000)
}
}

random_box_color()




});


</script>
<main class="desktop_hero">
<section>
<div id="grid">
{#each Array(10000)}
<div 
class="grid_box"
role="presentation"
onmousemove={color_switcher}
></div>
{/each}
</div>
<div class="container">
<form>
<input id="text_input" bind:value={text} />
</form>
</div>

</section>

</main>

<main class="mobile_hero">
<section>
<div class="container">
<form>
<input id="text_input" bind:value={text} />
</form>
</div>

</section>
</main>

<style>

@import url('https://fonts.googleapis.com/css2?family=Bitcount+Single:wght@100..900&display=swap');

@import url('https://fonts.googleapis.com/css2?family=Google+Sans+Code:ital,wght,MONO@0,300..800,1;1,300..800,1&display=swap');

@import url('https://fonts.googleapis.com/css2?family=Pixelify+Sans:wght@400..700&display=swap');

* {
font-family: "Pixelify Sans", sans-serif;
font-size: 8rem;
}

.mobile_hero {
display: none;
}



.desktop_hero {
background-color: transparent;
display: flex;
flex-direction: column;
align-items: center;
justify-content: center;
padding: 0vh 0vw 0vh 0vw;
gap: 0px;
position: relative;
height: 100%;
}

form {
background-color: transparent;
z-index: 100;
display: flex;
align-items: center;
justify-content: center;
flex: 1;
min-width: 100%;
}

input {
min-width: 0;
text-align: center;
flex: 1;
background-color: transparent;
border: none;
outline: none;
color: rgba(0,0,0,0.2);
padding: 0px 0px;
caret-color: orange;
}

section {
width: 100%;
max-height: 60vh;
margin-bottom: 10px;
flex: 1;
background-color: rgba(0,0,0,0);
border-radius: 0px;
border-bottom: 0.1px solid #eeeeee;
overflow: hidden;
position: relative;
}


#grid {
display: grid;
grid-template-columns: repeat(100, 1fr);
grid-template-rows: repeat(100, 1fr);
width: 100%;
aspect-ratio: 1/1;
border-top: 0.1px solid #eeeeee;
border-bottom: 0.1px solid #eeeeee;
border-radius: 0px;
overflow: hidden;
gap: 0px;
background-color: white;
}

.grid_box {
background-color: rgba(255,255,255,0);
border: 0.1px solid #eeeeee;
transition: background-color 1s linear, hover 1s linear alternate infinite ;
border-radius: 0px;
}

.grid_box:hover {
border-radius: 0px;
background-color: black;
}


.container {
position: absolute;
width: 100%;
z-index: 1000;
top: calc(50% - 3rem);
}

@media (max-width: 700px) {


.desktop_hero {
display: none;
}

* {
font-family: "Bitcount Single", system-ui;
font-size: 3rem;
}
.mobile_hero {
background-color: transparent;
display: flex;
flex-direction: column;
align-items: center;
justify-content: center;
padding: 0vh 0vw 0vh 0vw;
gap: 20px;
position: relative;
height: 100%;
}

form {
background-color: transparent;
z-index: 100;
display: flex;
align-items: center;
justify-content: center;
flex: 1;
min-width: 100%;
}

input {
min-width: 0;
text-align: center;
flex: 1;
background-color: transparent;
border: none;
outline: none;
color: lightgrey;
padding: 0px 30px;
caret-color: orange;
}

section {
width: 100%;
margin-bottom: 60px;
flex: 1;
background-color: rgba(0,0,0,1);
border-radius: 0px;
border: 0px solid black;
overflow: hidden;
box-shadow: -5px 5px 10px rgba(0,0,0,0.3);
}


}


</style>
