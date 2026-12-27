<script>
import Header from "./Header.svelte";
import Search from "./Search.svelte";
import Hero from "./Hero.svelte";
import Welcome from "./Welcome.svelte";
import Signup from "./Signup.svelte";
</script>


<Header />
<Search />
<section>
<Hero />
<Welcome />
<Signup />
</section>

<style>
section {
margin-left: 4vw;
overflow: hidden;
}

</style>
