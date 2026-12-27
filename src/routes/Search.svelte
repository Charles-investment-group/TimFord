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
search {
position: fixed;
background-color: transparent;
width: 100vw;
height: 50px;
display: flex;
align-items: center;
justify-content: center;
}

.search_img {
width: 2rem;
height: 2rem;
}

.search_container {
display: flex;
align-items: center;
justify-content: center;
border: 1px solid rgba(255,255,255,0.8);
background-color: rgba(255,255,255,0.5);
gap: 5px;
}

input {
width: 30vw;
outline: none;
border: none;
}
</style>
