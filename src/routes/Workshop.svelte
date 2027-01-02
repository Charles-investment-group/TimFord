<script>
import workshop_prompts from "./workshop.json";
let work_toggle = $state(false);
function workshop_toggle() {
  work_toggle = !work_toggle;
}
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
console.log(workshop_prompts)




});

</script>

<div class="workshop_heading">
<h2>Meet <span>Chloe</span>, your helpful workshop assistant.</h2>
</div>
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
<section class="prompt_container">
{#each workshop_prompts as prompt}
<div class="workshop_prompts">
<h3>{prompt.name}</h3>
<p>{prompt.prompt}</p>
</div>
{/each}
<button
onclick={workshop_toggle}
class="prompt_button">{!work_toggle ? "open":"close"}</button>
</section>
</section>

<style>
@import url('https://fonts.googleapis.com/css2?family=Google+Sans+Code:ital,wght,MONO@0,300..800,1;1,300..800,1&display=swap');

@import url('https://fonts.googleapis.com/css2?family=Bitcount+Single:wght@100..900&display=swap');

* {
font-family: "Google Sans Code", monospace;
}

.workshop_heading {
width: 100%;
display: flex;
align-items: center;
justify-content: center;
padding-bottom: 30px;
}

section {
background-color: rgba(0,0,0,0);
width: calc(100%);
height: calc(100%);
padding: 0vh 0vw;
position: relative;
}

h2 {
color: black;
font-size: clamp(1rem, 3vw, 4rem);
background-color: rgba(255,255,255,0.0);
padding: 5px 20px;
border-radius: 10px;
min-height: 30px;
font-weight: 300;
}

h3 {
font-weight: 300;
color: rgba(0,0,0,0.9);
}

p {
font-weight: 100;
color: rgba(0,0,0,0.7);
}


.workshop_prompts {
background-color: transparent;
border-radius: 0px;
padding: 50px 0px 50px 0px; 
border-bottom: 1px dotted #cccccc;
margin: 0px 50px;
}

span {
font-size: clamp(1rem, 3vw, 4rem);
font-weight: 600;
/*font-family: "Bitcount Single", monospace;*/

}

.prompt_container {
position: absolute;
top: 0px;
left: 0px;
background-color: transparent;
width: calc(100% - 20vw);
margin: 50px 10vw;
display: grid;
grid-template-columns: repeat(1, 1fr);
grid-template-rows: repeat(8, 1fr);
gap: 0px;
max-height: 70vh;
overflow-y: scroll;
border: 1px dotted #cccccc;
border-radius: 30px;
scrollbar-width: none;
-ms-overflow-style: none;
backdrop-filter: blur(10px);

}

.workshop_prompts::-webkit-scrollbar {
display: none;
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


</style>
