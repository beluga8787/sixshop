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
    <article class="prod-card">
        <RouterLink class="prod-img" :to="`/products/${product.id}`"> 
            <img  :src="product.image" alt="">
        </RouterLink>
        <RouterLink class="prod-name" :to="`/products/${product.id}`">{{ product.name }}</RouterLink>
        <p class="prod-price">${{ product.price }}</p>
        <button class="prod-btn">+</button>
    </article>
</template>

<style scoped>
.prod-card {
    display: grid;
    grid-template-columns: 1fr auto 1fr;
    grid-template-rows: 1fr;
    border-radius: 2rem;
    padding: 1rem;
    margin: 0.5rem 0.5rem;
    justify-content: center;
    width: 300px;
    overflow: hidden;
    background: linear-gradient(to right, rgb(170, 0, 153), rgb(126, 1, 126));
    box-shadow: 0 15px 15px rgba(0, 0, 0, 60%);
    transition: box-sadow .2s, transform .2s;
    height: 230px;
    &:hover {
        
        transform: translateY(-2px);
    }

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


.prod-name {
    display: flex;
    font-size: 2.0rem;
    text-decoration: none;
    grid-column: 3;
}
.prod-btn {
    
    width: 60px;
    height: 40px;
    justify-self: right;
    border-radius: 2rem;
    background-color: rgb(0, 24, 0);
    grid-column: 3;
    
    
}
.prod-price {
    font-size: 1.5rem;
    grid-column: 3;
}
@media (max-width: 700px) {
.prod-card {
margin: 0.2rem 0.2rem;
width: 190px;
height: 300px;
justify-content: center;
justify-items: center;
justify-self: center;

}
.prod-img {
    width: 150px;
    height: 150px;
    grid-column: 2;
}
.prod-name {
    font-size: 1.5rem;
    grid-column: 2;
    justify-self: center;
    align-self: top;
}
.prod-price {
    font-size: 1.2rem;
    grid-column: 2;
    justify-self: center;


}
.prod-btn {
    width: 50px;
    height: 30px;
    grid-column: 2;
    justify-self: center;

}
}
</style>