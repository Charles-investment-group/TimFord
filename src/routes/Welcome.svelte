<script>
import Details from "./Welcome.json";
</script>

<main>
{#each Details as box}
<div class="welcome_details_container container">
<h2>{box.title}</h2>
<p>{box.description}</p>
</div>
{/each}
{#each Details as box}
<div class="welcome_details_container container">
<h2>{box.title}</h2>
<p>{box.description}</p>
</div>
{/each}
</main>

<style>
@import url('https://fonts.googleapis.com/css2?family=Google+Sans+Code:ital,wght,MONO@0,300..800,1;1,300..800,1&display=swap');

* {
font-family: "Google Sans Code", monospace;
}
main {
display: flex;
background-color: white;
height: 100%;
width: max-content;
margin: 0vh 0vw;
padding: 30px 70px;
border-radius: 0px;
overflow-x: scroll;
gap: 30px;
animation: scroll 60s linear infinite;
}

@keyframes scroll {
  from {
    transform: translateX(-1.1%);
  }
  to {
    transform: translateX(-50%);
  }
}
.welcome_details_container {
border: 1px dotted silver;
box-shadow: -3px 3px 5px rgba(0,0,0,0);
min-width: 300px;
width: 30vw;
min-height: 150px;
height: 30vh;
padding: 0ch 3ch;
border-radius: 20px;
}

.container {
  background-size: 2px 2px;
    background-image: radial-gradient(
    circle at 0%,
    #ffffff 1px,
    #eeeeee 2px
  );
}

h2 {
opacity: 0.7;
transition: all 0.3s linear;
}

p {
opacity: 0.5;
transition: all 0.3s linear;
}

.welcome_details_container:hover p,
.welcome_details_container:hover h2 {
opacity: 1;
}



</style>
