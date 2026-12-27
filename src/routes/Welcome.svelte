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
* {
font-family: "Google Sans Code", monospace;
}
main {
display: flex;
background-color: white;
height: 100vh;
width: max-content;
margin: 5vh 0vw 0vh 0vw;
padding: 40px 70px;
border-radius: 0px;
overflow-x: scroll;
gap: 2vw;
animation: scroll 30s linear infinite;
}

@keyframes scroll {
  from {
    transform: translateX(0%);
  }
  to {
    transform: translateX(-50%);
  }
}
.welcome_details_container {
border: 2px solid grey;
box-shadow: -3px 3px 5px rgba(0,0,0,0.1);
min-width: 300px;
width: 30vw;
min-height: 150px;
height: 30vh;
padding: 20px;
border-radius: 30px;
}

.container {
  background-size: 3px 3px;
    background-image: radial-gradient(
    circle at 0%,
    #ffffff 1px,
    #ececec 2px
  );
}


</style>
