<script>
import search from '$lib/assets/search-5-svgrepo-com.svg';
</script>

<search>
<form action="/search">
<label for="search_field"></label>
<div class="search_container">
<div class="search_img_container">
<img class="search_img" src={ search } alt="search icon" />
</div>
<input id="search_field" name="query" type="search" placeholder="Search"/>
</div>
</form>
</search>

<style>
* {
font-size: 1.2rem;
}

search {
position: fixed;
background-color: transparent;
width: 100vw;
height: 50px;
display: flex;
align-items: center;
justify-content: center;
z-index: 100;
padding: 10px;
}

.search_img {
padding-top: 2px;
width: 2rem;
height: 2rem;
}

.search_container {
display: flex;
align-items: center;
justify-content: center;
border: 1px solid black;
background-color: alpha(from lightsalmon / 80%);
gap: 5px;
padding: 2px 10px;
backdrop-filter: blur(5px);
border-radius: 100px;
transition: all 0.3s;
}


.search_container:hover, .search_container:focus-within {
box-shadow: 0px 0px 500px silver;
background-color: alpha(from lightsalmon / 100%);

}



input {
width: 30vw;
outline: none;
border: none;
background-color: transparent;
}


@media (max-width: 700px) {
* {
display: none;
}

}



</style>
