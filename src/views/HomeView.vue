<template>
<div>
    <header>
   <h1>Välkommen till Vendis Burgers</h1>
   <img class="banner" src="/img/bakgrund.jpg" alt="">
</header>
<main>

    <section id="burgare">
   <h2>Val av burgare</h2>
   <p>Välj burgare från alternativen nedan</p>

   <div class="burgarlista">

<div class="burgarlista">
  <Burger
    v-for="burger in burgers"
    :key="burger.name"
    :burger="burger"
    v-on:orderedBurger="addToOrder($event)"
  />
</div>
</div>
</section>

   <section id="kunduppgifter">
   <h2>Personliga uppgifter</h2>
   <p>Nödvändig information från dig som kund</p>

   <p>
    <label for="namn">Fullständigt namn</label><br>
    <input type="text" id="namn" v-model="namn" placeholder="För- och efternamn">
  </p>

  <p>
    <label for="epost">E-post</label><br>
    <input type="email" id="epost" v-model="epost" placeholder="namn@exempel.se">
  </p>


  <p>
  <label for="betalningsmetod">Betalningsmetod</label><br>
  <select id="betalningsmetod" v-model="betalningsmetod">
    <option>Kort</option>
    <option>Swish</option>
    <option>PayPal</option>
    <option>Faktura</option>
  </select>
</p>

<div>
  Kön<br>
  <label><input type="radio" v-model="kon" value="man"> Man</label><br>
  <label><input type="radio" v-model="kon" value="kvinna"> Kvinna</label><br>
  <label><input type="radio" v-model="kon" value="vill-inte-ange"> Vill inte ange</label>
</div>
<br>

 <p>Markera leveransadress på kartan nedan:</p>

 <div class="map-scroll">
  <div id="map" v-on:click="setLocation">
    <span
      class="map-target"
      v-bind:style="{ left: location.x + 'px', top: location.y + 'px' }"
    >T</span>
  </div>
</div>

   </section>


   <button type="button" v-on:click="skickaBestallning">
      <img src="/img/skicka.png" alt="" width="20">
      Skicka beställning
    </button>

</main>

<hr>
<footer>
    <p>&copy; 2026 Vendis Burgers Inc.</p>
</footer> 

  

</div>
</template>

<script>
import Burger from '../components/OneBurger.vue'
import menu from '../assets/menu.json' 
import io from 'socket.io-client'

const socket = io("localhost:3000");

function MenuItem(name, url, kCal, gluten, lactose, egg) {
    this.name = name;
    this.url = url;
    this.kCal = kCal;
    this.gluten = gluten;
    this.lactose = lactose;
    this.egg = egg
}


export default {
  name: 'HomeView',
  components: {
    Burger
  },
  data: function () {
    return {
      burgers: menu,
      orderedBurgers: {},
      location: { x: 0, y: 0 },
      namn: '',
      epost: '',
      betalningsmetod: 'Kort',
      kon: 'vill-inte-ange'
    }
  },
  methods: {
    getOrderNumber: function () {
      return Math.floor(Math.random()*100000);
    },
    skickaBestallning() {
    console.log({
      namn: this.namn,
      epost: this.epost,
      betalningsmetod: this.betalningsmetod,
      kon: this.kon, 
      burgare: this.orderedBurgers,
      location: { x: this.location.x, y: this.location.y }
    })

socket.emit('addOrder', {
  orderId: this.getOrderNumber(),
  details: {
    x: this.location.x,
    y: this.location.y,
    namn: this.namn,
    epost: this.epost,
    kon: this.kon,
    betalningsmetod: this.betalningsmetod
  },
  orderItems: {...this.orderedBurgers}
})

},

  addToOrder(event) {
  if (event.amount === 0) {
    delete this.orderedBurgers[event.name]
  } else {
    this.orderedBurgers[event.name] = event.amount
  }
}, 
setLocation(event) {
  const mapBounds = event.currentTarget.getBoundingClientRect()
  this.location.x = Math.round(event.clientX - mapBounds.left)
  this.location.y = Math.round(event.clientY - mapBounds.top)
}

  }
}

</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Agbalumo&family=Cormorant:wght@700&display=swap');
body {
    font-size: 12pt;
    font-family: Georgia, serif;
}

p {
    color: rgb(0, 0, 0);
}

h1 {
    font-family: 'Agbalumo';
    font-size: 36pt;
}
footer, nav ul {
    max-width: none;
    margin: 0 auto 0 auto;
    text-align: left;
}
main {
    background-color: white;
}

/* nav ul li {
    display: inline-block;
    background-color: grey;
    padding: 1em;
    margin: 1em;
} */

header {
    background-size: cover;
    overflow: hidden;
    width: 100%;
    height: 200px;
   
}

header h1 {
    position: absolute;
    top: 24px;
    left: 0;
    right: 0;
    z-index: 1;
    margin: 0;
    padding: 0 12px;
    text-align: center;
}

nav ul {
    display: grid;
    grid-template-columns: repeat(auto-fill, 9.25em);
    gap: 1em;
    padding: 0;
}

nav li {
    display: block;
    background-color: grey;
    padding: 1em;
}

.Very-good {
    color: green;
}

.Master {
    color: green;
    font-weight: bold;
}

.allergener {
    font-weight: bold;
}

#burgare {
    background-color: rgb(248, 229, 203);
    color: rgb(128, 21, 94);
}

#kunduppgifter {
    background-color: rgb(248, 216, 216);
    color: rgb(6, 6, 6);
}
#burgare p {
    color: inherit;
}

button:hover {
    background-color: #ef9219;
    cursor: pointer;
}


main button {
    margin-top: 16px;
}

.burgare {
    margin: 4px;
    padding: 6px;
}

#burgare,
#kunduppgifter {
    border: 2px dashed currentColor;
    padding: 10px;
    margin: 10px;
}

header {
    width: calc(100% - 20px);
    margin: 0 auto;
    position: relative;
    height: 180px;
    overflow: hidden;
}

.banner {
    display: block;
    width: 100%;
    height: auto;
    opacity: 0.5;
}

.burgarlista {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
}

.burgarlista img {
    max-width: 100%;
    height: auto;
}

  .map-scroll {
  width: 100%;
  height: 400px;
  overflow: scroll;
}

#map {
  position: relative;
  width: 1920px;
  height: 1078px;
  background: url("/img/polacks.jpg") no-repeat;
}

.map-target {
  position: absolute;
  transform: translate(-50%, -50%);
  pointer-events: none;
  background-color: white;
  color: black;
  border: 2px solid black;
  border-radius: 50%;
  padding: 2px 6px;
}

</style>