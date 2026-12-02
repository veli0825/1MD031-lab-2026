<template>
    <div class="burgare">
        <h3>{{ burger.name }}</h3>
        <img :src="burger.url" :alt="burger.name">

        <p>{{ burger.kCal }} kcal</p>

        <p>Innehåll:</p>
        <ul class="allergener">
            <li v-if="burger.lactose">Laktos</li>
            <li v-if="burger.gluten">Gluten</li>
            <li v-if="burger.egg">Ägg</li>
        </ul>
        <p>Antal: {{ amountOrdered }}</p>
  <button type="button" v-on:click="decreaseAmount" :disabled="amountOrdered === 0">
  Ta bort

  </button>
  <button type="button" v-on:click="increaseAmount">Lägg till</button>
    </div>
</template>

<script>
export default {
  name: 'OneBurger',
  props: {
    burger: Object
  },
  emits: ['orderedBurger'],
data() {
  return {
    amountOrdered: 0
  }
},

methods: {
  increaseAmount() {
  this.amountOrdered++
  this.$emit('orderedBurger', {
    name: this.burger.name,
    amount: this.amountOrdered
  })
},
decreaseAmount() {
  this.amountOrdered--
  this.$emit('orderedBurger', {
    name: this.burger.name,
    amount: this.amountOrdered
  })
}
}
}
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>
.burgare img {
    display: block;
    width: 170px;
    max-width: 100%;
    height: 170px;
    object-fit: contain;
}

.burgare h3 {
  min-height: 2lh;
}

</style>