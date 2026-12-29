<script>

</script>

<main>

<section>
<div>
<article>
<h2>Signup Today</h2>
<p>Signup to receive emails, and updates.</p>
</article>
</div>

<form class="stackedForm">
  <ul class="wrapper">
    <li style="--i:4;">
      <input required="" placeholder="Name" type="text" class="input" />
    </li>
    <li style="--i:3;">
      <input
        name="phone"
        required=""
        placeholder="Phone number"
        class="input"
      />
    </li>
    <li style="--i:2;">
      <input
        name="email"
        required=""
        placeholder="E-mail"
        type="email"
        class="input"
      />
    </li>
    <button style="--i:1;"><span>Submit</span></button>
  </ul>
</form>
</section>


</main>

<style>

main {
width: 100%;
height: 60vh;
display: flex;
align-items: center;
justify-content: center;
margin: 50vh 0px 10vh 0px;
}

section {
background: linear-gradient(rgba(0,0,0,1));
width: 88vw;
height: 100%;
border-radius: 50px;
display: flex;
align-items: center;
justify-content: center;
border: 2px solid black;
box-shadow: -5px 5px 20px rgba(0,0,0,0.1);
gap: 0vw;
}

div {
flex: 1;
background-color: transparent;
height: 100%;
position: relative;
}

article {
position: absolute;
top: 40px;
left: 40px;
color: white;
}


form {
scale: 1;
margin-top: 0px;
flex: 1;
background-color: transparent;
height: 100%;
position: relative;
}

ul {
position: absolute;
bottom: 80px;
left: 180px;
scale: 1.3;
}


.stackedForm {
  --form-btn-color-3: #004170;
  --form-btn-color-2: #309490;
  --form-btn-color-1: #00c0a3;
  --form-btn-color: #adc3b4;
  --form-btn-color: #8cffbb;

  --form-btn-active-color: lightgreen;
  --form-accent-border: 5px solid black;
  --form-rotation: rotate3d(0, 1, 0, 180deg);
  --form-text-padding-left: 20px;

  transform: var(--form-rotation);
}

.stackedForm .wrapper {
  position: relative;
  transform: skewY(-14deg);
}

.stackedForm .wrapper li,
.stackedForm button {
  position: relative;
  list-style: none;
  width: 238px;
  height: 70px;
  padding: 0;
  border: none;
  z-index: var(--i);
  transition: 0.3s;
  color: navy;
  
}


.stackedForm button {
width: 254px;
}

.stackedForm .wrapper li::before,
.stackedForm button::before {
  position: absolute;
  content: "";
  top: 0;
  left: -65px;
  width: 60px;
  height: 70px;
  transform-origin: right;
  transform: skewY(45deg);
  transition: 0.3s;
  border-left: var(--form-accent-border);
  background-size: 3px 3px;
    background-image: radial-gradient(
    circle at 0%,
    #303030 1px,
    #505050 2px
  );

}

.stackedForm .wrapper li::after,
.stackedForm button::after {
  position: absolute;
  content: "";
  width: 254px;
  height: 60px;
  top: -65px;
  left: 0;
  transform-origin: bottom;
  transform: skewX(45deg);
  transition: 0.3s;
  border-right: var(--form-accent-border);
  border-top: var(--form-accent-border);

}

.stackedForm li .input {
  outline: none;
  border: none;
  border-left: var(--form-accent-border);
  padding: 0 var(--form-text-padding-left);
  width: 90%;
  height: 70px;
  color: #fffdd0;
  transform: var(--form-rotation);

}

.stackedForm li .input::placeholder {
  color: #dddddd;
}

.stackedForm li .input:focus {
  outline: none;
  border-top: none;
  border-right: none;
  border-bottom: none;
  border-left: var(--form-accent-border);
}

.stackedForm button {
  background: var(--form-btn-color);
  background-size: 3px 3px;
    background-image: radial-gradient(
    circle at 0%,
    #ffffff 1px,
    var(--form-btn-color) 2px
  );
}

.stackedForm button::before {
  background: var(--form-btn-color);
  background-size: 3px 3px;
    background-image: radial-gradient(
    circle at 0%,
    rgba(0,0,0,0.2) 1px,
    var(--form-btn-color) 2px
  );

}

.stackedForm button::after {
  background: var(--form-btn-color);
  background-size: 3px 3px;
    background-image: radial-gradient(
    circle at 0%,
    rgba(0,0,0,0) 1px,
    var(--form-btn-color) 2px
  );

}

.stackedForm button span {
  display: block;
  transform: var(--form-rotation);
}

.stackedForm .wrapper li:nth-child(1),
.stackedForm .wrapper li:nth-child(1)::before,
.stackedForm .wrapper li:nth-child(1)::after,
.stackedForm .wrapper li:nth-child(1) .input {
  background-color: var(--form-btn-color-3);
  }

.stackedForm .wrapper li:nth-child(2),
.stackedForm .wrapper li:nth-child(2)::before,
.stackedForm .wrapper li:nth-child(2)::after,
.stackedForm .wrapper li:nth-child(2) .input {
  background-color: var(--form-btn-color-2);
}

.stackedForm .wrapper li:nth-child(3),
.stackedForm .wrapper li:nth-child(3)::before,
.stackedForm .wrapper li:nth-child(3)::after,
.stackedForm .wrapper li:nth-child(3) .input {
  background-color: var(--form-btn-color-1);
}


.stackedForm .wrapper li:nth-child(1)::before {
 background-size: 3px 3px;
    background-image: radial-gradient(
    circle at 0%,
    rgba(0,0,0,0.5) 1px,
    var(--form-btn-color-3)  2px
  );
}


.stackedForm .wrapper li:nth-child(1)::after {
 background-size: 3px 3px;
    background-image: radial-gradient(
    circle at 0%,
    rgba(0,0,0,0.2) 1px,
    var(--form-btn-color-3)  2px
  );
}

.stackedForm .wrapper li:nth-child(1) input {
 background-size: 3px 3px;
    background-image: radial-gradient(
    circle at 0%,
    var(--form-btn-color-3)  1px,
    rgba(255,255,255,0.1)  2px
  );
}


.stackedForm .wrapper li:nth-child(2)::before {
 background-size: 3px 3px;
    background-image: radial-gradient(
    circle at 0%,
    rgba(0,0,0,0.5) 1px,
    var(--form-btn-color-2)  2px
  );
}


.stackedForm .wrapper li:nth-child(2)::after {
 background-size: 3px 3px;
    background-image: radial-gradient(
    circle at 0%,
    rgba(0,0,0,0.2) 1px,
    var(--form-btn-color-2)  2px
  );
}

.stackedForm .wrapper li:nth-child(2) input {
 background-size: 3px 3px;
    background-image: radial-gradient(
    circle at 0%,
    var(--form-btn-color-2)  1px,
    rgba(255,255,255,0.1)  2px
  );
}


.stackedForm .wrapper li:nth-child(3)::before {
 background-size: 3px 3px;
    background-image: radial-gradient(
    circle at 0%,
    rgba(0,0,0,0.5) 1px,
    var(--form-btn-color-1)  2px
  );
}


.stackedForm .wrapper li:nth-child(3)::after {
 background-size: 3px 3px;
    background-image: radial-gradient(
    circle at 0%,
    rgba(0,0,0,0.2) 1px,
    var(--form-btn-color-1)  2px
  );
}

.stackedForm .wrapper li:nth-child(3) input {
 background-size: 3px 3px;
    background-image: radial-gradient(
    circle at 0%,
    var(--form-btn-color-1)  1px,
    rgba(255,255,255,0.1)  2px
  );
}

.stackedForm .wrapper button::before {
 background-size: 3px 3px;
    background-image: radial-gradient(
    circle at 0%,
    rgba(0,0,0,0.5) 1px,
    var(--form-btn-color)  2px
  );
}


.stackedForm .wrapper button::after {
 background-size: 3px 3px;
    background-image: radial-gradient(
    circle at 0%,
    rgba(0,0,0,0.2) 1px,
    var(--form-btn-color)  2px
  );
}

.stackedForm .wrapper button {
 background-size: 3px 3px;
    background-image: radial-gradient(
    circle at 0%,
    rgba(0,0,0,0.05) 1px,
    var(--form-btn-color)  2px
  );
}


.stackedForm .wrapper li:hover,
.stackedForm button:hover,
.stackedForm .wrapper li:has(input:focus),
.stackedForm button:focus {
  transform: translateX(-35px);
}

.stackedForm button:hover,
.stackedForm button:hover::before,
.stackedForm button:hover::after,
.stackedForm button:focus,
.stackedForm button:focus::before,
.stackedForm button:focus::after {
  background-color: var(--form-btn-active-color);
}

.stackedForm button:active {
  transform: translateX(0px);
}

</style>
