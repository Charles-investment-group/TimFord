<script>

function get_color() {
let num = Math.random()
if (num <= 0.3 ) return "blue";
if (num <= 0.6)  return "darkblue";
return "black";
}

function color_switcher(event) {
const target = event.target;
target.style.backgroundColor = get_color();
setTimeout(()=>{
target.style.backgroundColor = "";
},300); 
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
},300);
await sleep(100)
}
}

random_box_color()

});

</script>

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
<article>
<h2>Meet Chloe, your helpful workshop assistant.</h2>
<p></p>
</article>
</section>

<style>

section {
background-color: rgba(0,0,0,0);
width: calc(100% - 60px);
height: 100vh;
padding: 30px;
}

#grid {
display: grid;
grid-template-columns: repeat(100, 1fr);
grid-template-rows: repeat(100, 1fr);
width: 100%;
aspect-ratio: 1/1;
border: 2px solid lightgrey;
border-radius: 30px;
overflow: hidden;
gap: 0px;
box-shadow: 0px 3px 10px rgba(0,0,0,0.2);
background: linear-gradient(white, grey);
}

.grid_box {
background-color: rgba(0,0,0,0);
border: 0.5px solid rgba(10,10,10,1);
transition: background-color 1s linear;
border-radius: 0px;
}



</style>
