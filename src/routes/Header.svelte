<script>
import double_right_icon from '$lib/assets/double-right-svgrepo-com.svg';
import settings_icon from '$lib/assets/setting-1-svgrepo-com.svg';
import workshop from '$lib/assets/edit-svgrepo-com.svg';
import shopping_icon from '$lib/assets/shopping-bag-5-svgrepo-com.svg';
import home_icon from '$lib/assets/home-6-svgrepo-com.svg';
import info from '$lib/assets/info-svgrepo-com.svg';
import docs from '$lib/assets/book-svgrepo-com.svg';
</script>


<header>
<nav>
<a class="double_right" href="#"><img class="header_icons" src={ double_right_icon } alt="#" /></a>
<div class="nav_links_container">
<a class="header_link" href="#"><img class="header_icons" src={ home_icon } alt="#" /></a>
<a class="header_link" href="#"><img class="header_icons" src={ docs } alt="#" /></a>
<a class="header_link" href="#"><img class="header_icons" src={ workshop } alt="#" /></a>
<a class="header_link" href="#"><img class="header_icons" src={ shopping_icon } alt="#" /></a>

</div>
<a class="header_link" href="#"><img class="header_icons" src={ info } alt="#" /></a>
<a class="settings_icon" href="#"><img class="header_icons" src={ settings_icon } alt="#" /></a>
</nav>
</header>

<style>
* {
z-index: 1000;
} 

header {
background-color: #ececec;
border-right: 1px solid rgba(0,0,0,0.2);
width: 4vw;
min-width: 20px;
min-height: calc(100vh - 6vh);
height: calc(100vh - 6vh);
padding: 3vh 0%;
z-index: 1000;
position: fixed;
box-shadow: 0px 0px 20px rgba(0,0,0,0.2);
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
</style>
