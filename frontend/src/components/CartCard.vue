<script setup>
import { RouterLink } from 'vue-router';
defineProps({
        product: {
            type: Object,
            required: true
        }
})
</script>

<template>
    <div class="cart-card">
        <RouterLink class="prod-img" :to="`/products/${product.id}`"> 
            <img  :src="product.image" alt="">
        </RouterLink>
    
        <div class="info">
            <RouterLink class="card-name" :to="`/products/${product.id}`">
                {{ product.name }}
            </RouterLink>
            <p class="card-price">{{ product.price }}</p>

        </div>

        <div class="counter">
            <button id="min">-</button>
            <span class="number"></span>
            <button id="plus">+</button>
        </div>
    </div>
</template>

<style scoped>
.cart-card {
    display: flex;
    justify-content: space-between;
    border-radius: 2rem;
    padding: 1rem;
    margin: 2rem;
    overflow: hidden;
    background: linear-gradient(to right, rgb(144, 0, 125), rgb(90, 0, 69));
    transition: box-sadow .2s, transform .2s;
    height: 230px;
     box-shadow: 0 15px 15px rgba(0, 0, 0, 60%);
    &:hover {
        
        transform: translateY(-2px);
    }
    
}

#min {
    
}
#plus {

}


.prod-img {
  aspect-ratio: 3/4;
  width: 120px;
  height: 120px;
  justify-content: center;
  align-items: center;
  overflow: hidden;
  border-radius: 1rem;
}
.prod-img img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}


.card-name {
    display: flex;
    font-size: 2.5rem;
    text-decoration: none;
    
}
.prod-btn {
    
    width: 60px;
    height: 40px;
    justify-self: right;
    border-radius: 2rem;
    background-color: rgb(0, 24, 0);
    grid-column: 2;
    
    
}
.card-price {
    font-size: 1.5rem;
    grid-column: 2;
}


</style>