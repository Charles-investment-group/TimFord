<script>

</script>

<main>

<section>
<!-- From Uiverse.io by MBerkayHamurcu --> 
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
}

section {
background-color: #eeeeee;
width: 88vw;
height: 100%;
border-radius: 50px;
display: flex;
align-items: center;
justify-content: center;
border: 1px solid lightgrey;
box-shadow: -3px 3px 10px rgba(0,0,0,0.05);
}

.stackedForm {
  --form-btn-color-3: #F9F1E5;
  --form-btn-color-2: #0e1428;
  --form-btn-color-1: #5E6F87;
  --form-btn-color: #1C3651;
  --form-btn-active-color: #0e1428;
  --form-rotation: rotate3d(0, 1, 0, 180deg);
  --form-text-padding-left: 20px;
}

.stackedForm {
  transform: var(--form-rotation);
}

.stackedForm .input,
.stackedForm button {
  width: 100%;
  height: 40px;
  position: relative;
  padding: 0px;
  border: 0.1px solid var(--form-btn-active-color);
}

.stackedForm button {
  background: var(--form-btn-color);
  border: none;
}

.stackedForm button span {
  display: block;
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
  width: 200px;
  z-index: var(--i);
  transition: 0.3s;
  color: white;
}

.stackedForm .wrapper li::before,
.stackedForm button::before {
  position: absolute;
  content: "";
  background: var(--form-btn-color);
  top: 0;
  left: -40px;
  width: 40px;
  height: 40px;
  transform-origin: right;
  transform: skewY(45deg);
  transition: 0.3s;
}

.stackedForm .wrapper li::after,
.stackedForm button::after {
  position: absolute;
  content: "";
  background: var(--form-btn-color);
  width: 200px;
  height: 40px;
  top: -40px;
  left: 0;
  transform-origin: bottom;
  transform: skewX(45deg);
  transition: 0.3s;
}

.stackedForm .wrapper li:nth-child(1)::after,
.stackedForm .wrapper li:nth-child(1)::before {
  background-color: var(--form-btn-color-3);
}

.stackedForm .wrapper li:nth-child(2)::after,
.stackedForm .wrapper li:nth-child(2)::before {
  background-color: var(--form-btn-color-2);
}

.stackedForm .wrapper li:nth-child(3)::after,
.stackedForm .wrapper li:nth-child(3)::before {
  background-color: var(--form-btn-color-1);
}

.stackedForm li .input {
  outline: none;
  border: none;
  padding: 0;
  padding-left: var(--form-text-padding-left);
  width: calc(90%);
  color: black;
  transform: var(--form-rotation);
}

.stackedForm li .input::placeholder {
  color: black;
}

.stackedForm li:nth-child(1) .input {
  background: var(--form-btn-color-3);
}

.stackedForm li:nth-child(2) .input {
  background: var(--form-btn-color-2);
}

.stackedForm li:nth-child(3) .input {
  background: var(--form-btn-color-1);
}

.stackedForm li:nth-child(1) .input:focus {
  outline: none;
  border: 0px solid var(--form-btn-color-3);
}

.stackedForm li:nth-child(2) .input:focus {
  outline: none;
  border: 0px solid var(--form-btn-color-2);
}

li:nth-child(3) .input:focus {
  outline: none;
  border: 0px solid var(--form-btn-color-1);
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
  background: var(--form-btn-active-color);
}

.stackedForm button:active {
  transform: translateX(0px);
}


</style>
