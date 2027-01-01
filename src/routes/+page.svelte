<script>
import Header from "./Header.svelte";
import Search from "./Search.svelte";
import Hero from "./Hero.svelte";
import Welcome from "./Welcome.svelte";
import Signup from "./Signup.svelte";
import Workshop from "./Workshop.svelte";
import Marvel from "./Footer.svelte";
</script>


<Header />
<Search />
<section>
<Hero />
<Welcome />
<Workshop />
<Signup />
<Marvel />
</section>

<style>
section {
margin-left: 4vw;
overflow: hidden;
}

@media (max-width: 700px) {
section {
margin-left: 0vw;
overflow: hidden;

}


}





</style>
