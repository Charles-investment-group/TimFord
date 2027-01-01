<script>
import footer_json from "./footer.json";

</script>

<footer>
{#each footer_json as column}
{@const char_count_1 = column.option_1.length}

<div class="column">
<ul>
<li><p class="column_heading">{column.heading}</p></li>
<li class="options" style:--char_count_1={char_count_1}>{column.option_1} <div class="animated_border_1"></div></li>
{#if column.option_2}
{@const char_count_2 = column.option_2.length}
<li class="options" style:--char_count_2={char_count_2}>{column.option_2} <div class="animated_border_2"></div></li>
{/if}
</ul>
</div>
{/each}
</footer>

<style>
@import url('https://fonts.googleapis.com/css2?family=Google+Sans+Code:ital,wght,MONO@0,300..800,1;1,300..800,1&display=swap');

* {
font-family: "Google Sans Code", monospace;
font-size: 1.1rem;
}

footer {
display: grid;
background-color: white;
border-top: 1px dotted silver;
grid-template-columns: repeat(4,1fr);
grid-template-rows: repeat(1,1fr);
width: calc(100% - 10vw);
padding: 50px 5vw 20vh 50px; 
}


ul {
list-style: none;
}

.column_heading {
color: #505050;
}

.options {
width: 100%;
display: flex;
flex-direction: column;
align-items: flex-start;
justify-content: center;
gap: 2px;
}

.animated_border_1,
.animated_border_2 {
width: 0%;
height: 3px;
margin-bottom: 2px;
border-radius: 100px;
background: linear-gradient(45deg, black);
transition: all 0.3s linear;
}

.options:hover .animated_border_1 {
background: linear-gradient(45deg, black);
width: calc(var(--char_count_1) * 1ch);
}

.options:hover .animated_border_2 {
background: linear-gradient(45deg,black);
width: calc(var(--char_count_2) * 1ch);
}



</style>
