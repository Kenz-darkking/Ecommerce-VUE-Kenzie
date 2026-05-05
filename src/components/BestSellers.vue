<template>
  <section class="best-sellers">
    <div class="best-sellers-container">
      <h2 class="best-sellers-title">BEST SELLER</h2>
      <p class="best-sellers-subtitle">Check out our most popular products</p>
      
      <div class="products-grid">
        <div
          class="product-card"
          v-for="(product, index) in products"
          :key="product.id"
          :style="{ animationDelay: `${index * 0.1}s` }"
        >
          <div class="card-inner">
            <div class="product-image">
              <template v-if="!product.imageSrc && typeof product.image === 'string' && product.image.length < 6">
                <div class="image-emoji">{{ product.image }}</div>
              </template>
              <template v-else>
                <img :src="product.imageSrc || laptop" alt="product" />
              </template>
            </div>

            <div class="product-body">
              <h3 class="product-name">{{ product.name }}</h3>

              <div class="product-rating">
                <span v-for="i in 5" :key="i" class="star">☆</span>
              </div>

              <div class="product-price">Harga: <span>Rp {{ formatPrice(product.price) }}</span></div>

              <div class="product-actions">
                <button class="btn-add-cart" @click="addToCart(product)">Add To Cart</button>
                <button class="btn-details" @click="viewDetails(product)">View Details</button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'
import { store } from '../store'
import { products } from '../products'
import laptop from '../assets/Laptop.jpeg'

const formatPrice = (price) => {
  return new Intl.NumberFormat('id-ID').format(price)
}

const addToCart = (product) => {
  store.addToCart(product)
}

const viewDetails = (product) => {
  store.selectedProduct = product
  store.currentPage = 'product-detail'
}
</script>

<style scoped>
.best-sellers {
  padding: 60px 20px 80px;
}

.best-sellers-container {
  max-width: 1200px;
  margin: 0 auto;
}

.best-sellers-title {
  text-align: center;
  font-size: 44px;
  font-weight: 900;
  margin: 0 0 30px 0;
  color: #111;
}

.products-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 36px;
  align-items: stretch;
}

.product-card {
  background: transparent;
  border-radius: 24px;
  animation: fadeInUp 0.6s ease-out both;
}

.card-inner {
  background: #e6e6e6;
  border-radius: 24px;
  padding: 28px 22px 30px;
  display: flex;
  flex-direction: column;
  align-items: center;
  min-height: 380px;
  box-shadow: 0 6px 18px rgba(0,0,0,0.06);
}

.product-image {
  width: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  margin-top: -10px;
  margin-bottom: 8px;
}

.product-image img {
  width: 160px;
  height: auto;
  object-fit: contain;
}

.image-emoji {
  font-size: 80px;
}

.product-body {
  width: 100%;
  text-align: center;
  margin-top: 6px;
}

.product-name {
  font-size: 28px;
  font-weight: 800;
  color: #111;
  margin: 10px 0 12px;
}

.product-rating {
  display: flex;
  justify-content: center;
  gap: 6px;
  margin-bottom: 14px;
}

.star {
  font-size: 20px;
  color: #111;
}

.product-price {
  font-size: 18px;
  font-weight: 800;
  margin-bottom: 18px;
}

.product-price span {
  color: #111;
  margin-left: 6px;
}

.product-actions {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-top: 6px;
}

.btn-add-cart {
  background: #ffe600;
  border: 2px solid #000;
  color: #000;
  padding: 12px 18px;
  border-radius: 10px;
  font-weight: 700;
  cursor: pointer;
}

.btn-add-cart:hover {
  filter: brightness(0.95);
}

.btn-details {
  background: #d93025;
  border: 2px solid #b71c1c;
  color: #fff;
  padding: 11px 18px;
  border-radius: 10px;
  font-weight: 700;
  cursor: pointer;
}

@media (max-width: 1024px) {
  .products-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 24px;
  }
}

@media (max-width: 640px) {
  .products-grid {
    grid-template-columns: repeat(1, 1fr);
    gap: 18px;
  }

  .best-sellers-title {
    font-size: 28px;
  }
}

@keyframes fadeInUp {
  from { opacity: 0; transform: translateY(18px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
