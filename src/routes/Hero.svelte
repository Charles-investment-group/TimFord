<script>
import power_icon from "$lib/assets/lightning-svgrepo-com.svg";
import {onMount} from "svelte";

let text = $state("");
const words = "Chloe Builds";

onMount(()=>{
let i = 0;
let timer = null;
let cancelled = false;
let deleting = false;

function type_text() {
console.log("tick:", { i, char: words[i], text, cancelled });
if (cancelled) return;
if (!deleting) {
  if (i <= words.length) {
    text = words.slice(0,i);
    i += 1;
    timer = setTimeout(type_text, 120);
  } 

  else {
    deleting = true;
    timer = setTimeout(type_text, 3000);
  }
} else {
if (i > 0) {
  i -= 1;
  text = words.slice(0,i);
  timer = setTimeout(type_text, 70);
} else { 
  deleting = false;
  timer = setTimeout(type_text, 400);

}
}
}

timer = setTimeout(type_text, 120);

return () => {
cancelled = true;
clearTimeout(timer)
};

});

</script>
<main class="desktop_hero">
<section>
<div class="container">
<form>
<input id="text_input" bind:value={text} />
</form>
</div>

</section>
<div class="powered_container">
<img class="power_icon" src={ power_icon } alt="lighting icon" /> 
<p>Powered by leading AI providers, including OpenAI, Google, Anthropic, and DeepSeek.</p>
</div>
</main>

<main class="mobile_hero">
<section>
<div class="container">
<form>
<input id="text_input" bind:value={text} />
</form>
</div>

</section>
<div class="powered_container">
<img class="power_icon" src={ power_icon } alt="lighting icon" /> 
<p>Powered by leading AI providers, including OpenAI, Google, Anthropic, and DeepSeek.</p>
</div>
</main>

<style>

@import url('https://fonts.googleapis.com/css2?family=Bitcount+Single:wght@100..900&display=swap');

@import url('https://fonts.googleapis.com/css2?family=Google+Sans+Code:ital,wght,MONO@0,300..800,1;1,300..800,1&display=swap');

* {
font-family: "Bitcount Single", system-ui;
font-size: 6rem;
}

.mobile_hero {
display: none;
}

p {
font-size: 0.8rem;
font-family: "Google Sans Code", monospace;
color: black;
}

.power_icon {
width: 1.2rem;
height: 1.2rem;
}

.powered_container {
display: flex;
align-items: center;
justify-content: center;
gap: 10px;
opacity: 0.5;
border: 2px solid black;
border-radius: 100px;
padding: 0px 20px;
position: absolute;
bottom: 0px;
right: 4vw;
z-index: 200;
height: 40px;
}

.desktop_hero {
background-color: transparent;
display: flex;
flex-direction: column;
align-items: center;
justify-content: center;
padding: 20vh 0vw 0vh 0vw;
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
width: 88vw;
margin-bottom: 60px;
flex: 1;
background-color: rgba(0,0,0,1);
border-radius: 50px;
border: 3px solid black;
overflow: hidden;
box-shadow: -5px 5px 10px rgba(0,0,0,0.3);
}

.container::after {
  content: "";
  position: absolute;
  inset: 0;
  z-index: 1;
  backdrop-filter: blur(3em) brightness(20);
  background-image: radial-gradient(
    circle at 0% 10%,
    #000 0,
    #0000 2px,
    hsl(0 0 0%) 2px
  );
  background-size: 3px 3px;
  border-radius: 0px;
  flex: 1;
}


.container {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1ch;
  position: relative;
  flex:1;
  height: 50vh;
  border-radius: 0px;
  --c: rgba(100,50,200,1);
  background-color: #000;
  background-image: radial-gradient(4px 100px at 0px 235px, var(--c), #0000),
    radial-gradient(4px 100px at 300px 235px, var(--c), #0000),
    radial-gradient(1.5px 1.5px at 150px 117.5px, var(--c) 100%, #0000 150%),
    radial-gradient(4px 100px at 0px 252px, var(--c), #0000),
    radial-gradient(4px 100px at 300px 252px, var(--c), #0000),
    radial-gradient(1.5px 1.5px at 150px 126px, var(--c) 100%, #0000 150%),
    radial-gradient(4px 100px at 0px 150px, var(--c), #0000),
    radial-gradient(4px 100px at 300px 150px, var(--c), #0000),
    radial-gradient(1.5px 1.5px at 150px 75px, var(--c) 100%, #0000 150%),
    radial-gradient(4px 100px at 0px 253px, var(--c), #0000),
    radial-gradient(4px 100px at 300px 253px, var(--c), #0000),
    radial-gradient(1.5px 1.5px at 150px 126.5px, var(--c) 100%, #0000 150%),
    radial-gradient(4px 100px at 0px 204px, var(--c), #0000),
    radial-gradient(4px 100px at 300px 204px, var(--c), #0000),
    radial-gradient(1.5px 1.5px at 150px 102px, var(--c) 100%, #0000 150%),
    radial-gradient(4px 100px at 0px 134px, var(--c), #0000),
    radial-gradient(4px 100px at 300px 134px, var(--c), #0000),
    radial-gradient(1.5px 1.5px at 150px 67px, var(--c) 100%, #0000 150%),
    radial-gradient(4px 100px at 0px 179px, var(--c), #0000),
    radial-gradient(4px 100px at 300px 179px, var(--c), #0000),
    radial-gradient(1.5px 1.5px at 150px 89.5px, var(--c) 100%, #0000 150%),
    radial-gradient(4px 100px at 0px 299px, var(--c), #0000),
    radial-gradient(4px 100px at 300px 299px, var(--c), #0000),
    radial-gradient(1.5px 1.5px at 150px 149.5px, var(--c) 100%, #0000 150%),
    radial-gradient(4px 100px at 0px 215px, var(--c), #0000),
    radial-gradient(4px 100px at 300px 215px, var(--c), #0000),
    radial-gradient(1.5px 1.5px at 150px 107.5px, var(--c) 100%, #0000 150%),
    radial-gradient(4px 100px at 0px 281px, var(--c), #0000),
    radial-gradient(4px 100px at 300px 281px, var(--c), #0000),
    radial-gradient(1.5px 1.5px at 150px 140.5px, var(--c) 100%, #0000 150%),
    radial-gradient(4px 100px at 0px 158px, var(--c), #0000),
    radial-gradient(4px 100px at 300px 158px, var(--c), #0000),
    radial-gradient(1.5px 1.5px at 150px 79px, var(--c) 100%, #0000 150%),
    radial-gradient(4px 100px at 0px 210px, var(--c), #0000),
    radial-gradient(4px 100px at 300px 210px, var(--c), #0000),
    radial-gradient(1.5px 1.5px at 150px 105px, var(--c) 100%, #0000 150%);
  background-size:
    300px 235px,
    300px 235px,
    300px 235px,
    300px 252px,
    300px 252px,
    300px 252px,
    300px 150px,
    300px 150px,
    300px 150px,
    300px 253px,
    300px 253px,
    300px 253px,
    300px 204px,
    300px 204px,
    300px 204px,
    300px 134px,
    300px 134px,
    300px 134px,
    300px 179px,
    300px 179px,
    300px 179px,
    300px 299px,
    300px 299px,
    300px 299px,
    300px 215px,
    300px 215px,
    300px 215px,
    300px 281px,
    300px 281px,
    300px 281px,
    300px 158px,
    300px 158px,
    300px 158px,
    300px 210px,
    300px 210px,
    300px 210px;
  animation: hi 150s linear infinite;
}

@keyframes hi {
  0% {
    background-position:
      0px 220px,
      3px 220px,
      151.5px 337.5px,
      25px 24px,
      28px 24px,
      176.5px 150px,
      50px 16px,
      53px 16px,
      201.5px 91px,
      75px 224px,
      78px 224px,
      226.5px 350.5px,
      100px 19px,
      103px 19px,
      251.5px 121px,
      125px 120px,
      128px 120px,
      276.5px 187px,
      150px 31px,
      153px 31px,
      301.5px 120.5px,
      175px 235px,
      178px 235px,
      326.5px 384.5px,
      200px 121px,
      203px 121px,
      351.5px 228.5px,
      225px 224px,
      228px 224px,
      376.5px 364.5px,
      250px 26px,
      253px 26px,
      401.5px 105px,
      275px 75px,
      278px 75px,
      426.5px 180px;
  }

  to {
    background-position:
      0px 6800px,
      3px 6800px,
      151.5px 6917.5px,
      25px 13632px,
      28px 13632px,
      176.5px 13758px,
      50px 5416px,
      53px 5416px,
      201.5px 5491px,
      75px 17175px,
      78px 17175px,
      226.5px 17301.5px,
      100px 5119px,
      103px 5119px,
      251.5px 5221px,
      125px 8428px,
      128px 8428px,
      276.5px 8495px,
      150px 9876px,
      153px 9876px,
      301.5px 9965.5px,
      175px 13391px,
      178px 13391px,
      326.5px 13540.5px,
      200px 14741px,
      203px 14741px,
      351.5px 14848.5px,
      225px 18770px,
      228px 18770px,
      376.5px 18910.5px,
      250px 5082px,
      253px 5082px,
      401.5px 5161px,
      275px 6375px,
      278px 6375px,
      426.5px 6480px;
  }
}


@media (max-width: 700px) {


.desktop_hero {
display: none;
}

* {
font-family: "Bitcount Single", system-ui;
font-size: 3rem;
}

p {
font-size: 0.8rem;
font-family: "Google Sans Code", monospace;
color: black;
}

.power_icon {
width: 1.2rem;
height: 1.2rem;
}

.powered_container {
display: flex;
align-items: center;
justify-content: center;
gap: 15px;
opacity: 0.4;
border: 0px solid black;
border-radius: 100px;
padding: 0px 0px;
position: absolute;
bottom: -20px;
left: 6vw;
z-index: 200;
height: 40px;
width: 90vw;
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

.container::after {
  content: "";
  position: absolute;
  inset: 0;
  z-index: 1;
  backdrop-filter: blur(3em) brightness(20);
  background-image: radial-gradient(
    circle at 0% 10%,
    #000 0,
    #0000 2px,
    hsl(0 0 0%) 2px
  );
  background-size: 3px 3px;
  border-radius: 0px;
  flex: 1;
}

.container {
height: 30vh;

}

}


</style>
