<script>
import double_right_icon from '$lib/assets/double-right-svgrepo-com.svg';
import settings_icon from '$lib/assets/setting-1-svgrepo-com.svg';
import workshop from '$lib/assets/edit-svgrepo-com.svg';
import shopping_icon from '$lib/assets/shopping-bag-5-svgrepo-com.svg';
import home_icon from '$lib/assets/home-6-svgrepo-com.svg';
import info from '$lib/assets/info-svgrepo-com.svg';
import docs from '$lib/assets/book-svgrepo-com.svg';

let toggle = false;
function toggle_switch() {
toggle = !toggle;
}
</script>

<header class="desktop_header" class:open={toggle}>
<nav>
<button 
onclick={toggle_switch}
class="double_right"><img class="header_icons" src={ double_right_icon } alt="#" /></button>
<div class="nav_links_container">
<a class="header_link" href="#">
<img class="header_icons" src={ home_icon } alt="#" />
{#if toggle}
<p class="header_link_text">Home</p>
{/if}
</a>
<a class="header_link" href="#"><img class="header_icons" src={ docs } alt="#" /></a>
<a class="header_link" href="#"><img class="header_icons" src={ workshop } alt="#" /></a>
<a class="header_link" href="#"><img class="header_icons" src={ shopping_icon } alt="#" /></a>

</div>
<a class="header_link" href="#"><img class="header_icons" src={ info } alt="#" /></a>
<a class="settings_icon" href="#"><img class="header_icons" src={ settings_icon } alt="#" /></a>
</nav>
</header>

<header class="mobile_header">
<nav>
<a class="header_link" href="#"><img class="header_icons" src={ home_icon } alt="#" /></a>
<a class="header_link" href="#"><img class="header_icons" src={ docs } alt="#" /></a>
<a class="header_link" href="#"><img class="header_icons" src={ workshop } alt="#" /></a>
<a class="header_link" href="#"><img class="header_icons" src={ shopping_icon } alt="#" /></a>
<a class="header_link" href="#"><img class="header_icons" src={ info } alt="#" /></a>
<a class="settings_icon" href="#"><img class="header_icons" src={ settings_icon } alt="#" /></a>
</nav>
</header>

<style>
@import url('https://fonts.googleapis.com/css2?family=Google+Sans+Code:ital,wght,MONO@0,300..800,1;1,300..800,1&display=swap');

* {
font-family: "Google Sans Code", monospace;
z-index: 1000;
font-size: clamp(1rem, 2vw, 3rem);
}

.mobile_header {
display: none;
}

.desktop_header {
background-size: 2px 2px;
    background-image: radial-gradient(
    circle at 0% 100%,
    grey 1px,
    #F4AB6A 0px
  );

border-right: 0px dotted rgba(0,0,0,0.1);
width: 4vw;
min-width: 20px;
min-height: calc(100vh - 6vh);
height: calc(100vh - 6vh);
padding: 3vh 0%;
z-index: 1000;
position: fixed;
box-shadow: 10px 0px 50px rgba(0,0,0,0.1);
display: flex;
align-items: center;
justify-content: center;
}

.header_link_text {
margin-top: 2.1ch;
}

.open {
width: 30vw;

}

nav {
height: 100%;
display: flex;
flex-direction: column;
align-items: center;
justify-content: space-between;
}

.nav_links_container {
height: 100%;
display: flex;
flex-direction: column;
align-items: center;
justify-content: flex-start;
gap: 2vh;

}

.header_icons {
width: 2.4rem;
height: 2.4rem;
transition: all 0.3s linear;
filter: invert();
opacity: 0.7;
}

.header_link {
display: flex;
align-items: center;
justify-content: center;
text-decoration: none;
gap: 5px;
color: black;
}

.header_link:hover .header_icons {
background-color: rgba(0,0,0,0);
border-radius: 0px;
aspect-ratio: 1/1;
opacity: 1;
filter: invert();
}

.double_right {
margin-bottom: 10vh;
opacity: 0.6;
}

.double_right .header_icons {
width: 1.5rem;
height: 1.5rem;

}

.settings_icon .header_icons {
opacity: 1;
background-color: rgba(0,0,0,0.08);
aspect-ratio: 1/1;
display: flex;
align-items: center;
justify-content: center;
border-radius: 10px;
}

.settings_icon:hover {
filter: invert();
background-color: white;
border-radius: 10px;
}

.double_right:hover {
opacity: 1;
}


@media (max-width: 700px) {
.desktop_header {
display: none;
}

.mobile_header {
background-color: transparent;
border-right: 1px solid rgba(0,0,0,0.2);
width: 100vw;
min-width: 100%;
min-height: calc(20px);
height: calc(50px);
padding: 20px 0px;
z-index: 1000;
position: fixed;
bottom: 0px;
box-shadow: none;
display: flex;
align-items: center;
justify-content: center;
}

nav {
height: 100%;
width: 80vw;
display: flex;
flex-direction: row;
align-items: center;
justify-content: space-between;
background-color: rgba(255,255,255,0.8);
backdrop-filter: blur(10px);
padding: 5px 20px;
border-radius: 20px;
border: 1px solid black;
box-shadow: 0px 3px 10px rgba(0,0,0,0.05);
}

.nav_links_container {
height: 100%;
display: flex;
flex-direction: row;
align-items: center;
justify-content: flex-start;
gap: 0vh;

}

.header_icons {
width: 2.1rem;
height: 2.1rem;
padding: 1px;
}

.header_link:hover .header_icons {
background-color: white;
border-radius: 10px;
padding: 1px;
aspect-ratio: 1/1;
filter: invert();
opacity: 1;
}

.double_right {
margin-bottom: 10vh;
opacity: 0.6;
}

.double_right .header_icons {
width: 1.5rem;
height: 1.5rem;

}

.settings_icon .header_icons {
opacity: 1;
background-color: rgba(0,0,0,0.08);
aspect-ratio: 1/1;
display: flex;
align-items: center;
justify-content: center;
border-radius: 10px;
}

.settings_icon:hover {
filter: invert();
background-color: white;
border-radius: 10px;
}

.double_right:hover {
opacity: 1;
}

}


</style>
