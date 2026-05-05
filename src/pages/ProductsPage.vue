<template>
  <div class="products-page">
    <div class="products-header">
      <h1>All Products</h1>
      <div class="products-filter">
        <button 
          v-for="category in categories" 
          :key="category"
          @click="selectedCategory = category"
          :class="{ active: selectedCategory === category }"
          class="filter-btn"
        >
          {{ category }}
        </button>
      </div>
    </div>

    <div class="products-container">
      <div class="products-grid">
        <div class="product-card" v-for="product in filteredProducts" :key="product.id" style="animation: fadeIn 0.6s ease-in-out">
          <div class="card-inner">
            <div class="product-image">
              <template v-if="!product.imageSrc && typeof product.image === 'string' && product.image.length < 6">
                <div class="image-emoji">{{ product.image }}</div>
              </template>
              <template v-else>
                <img :src="product.imageSrc || laptop" alt="product" />
              </template>
            </div>

            <div class="product-info">
              <h3 class="product-name">{{ product.name }}</h3>
              <p class="price">Harga: <span>Rp {{ formatPrice(product.price) }}</span></p>

              <div class="rating">
                <span v-for="i in 5" :key="i" class="star">☆</span>
                <span class="reviews">({{ product.reviews }})</span>
              </div>

              <p class="code">SKU: {{ product.code }}</p>

              <div class="product-actions">
                <button class="btn-cart" @click="addToCart(product)">Add To Cart</button>
                <button class="btn-details" @click="viewDetails(product)">View Details</button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { store } from '../store.js'
import { products } from '../products.js'
import laptop from '../assets/Laptop.jpeg'

const selectedCategory = ref('All')
const selectedProduct = ref(null)

const categories = computed(() => ['All', ...new Set(products.map(p => p.category))])

const filteredProducts = computed(() => {
  if (selectedCategory.value === 'All') {
    return products
  }
  return products.filter(p => p.category === selectedCategory.value)
})

const formatPrice = (price) => {
  return new Intl.NumberFormat('id-ID').format(price)
}

const addToCart = (product) => {
  store.addToCart(product)
  alert(`${product.name} ditambahkan ke keranjang!`)
}

const viewDetails = (product) => {
  store.selectedProduct = product
  store.currentPage = 'product-detail'
}
</script>

<style scoped>
.products-page {
  flex: 1;
  padding: 40px 20px 60px;
  max-width: 1400px;
  margin: 0 auto;
  width: 100%;
  animation: fadeIn 0.6s ease-in-out;
}

.products-filter {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin-top: 8px;
  margin-bottom: 18px;
}

.filter-btn {
  background: transparent;
  border: 1px solid #cfcfcf;
  color: #333;
  padding: 8px 12px;
  border-radius: 8px;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.18s ease;
  box-shadow: 0 2px 6px rgba(15,15,20,0.04);
}

.filter-btn:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 20px rgba(15,15,20,0.06);
}

.filter-btn.active {
  background: linear-gradient(90deg,#667eea,#8f6be6);
  color: #fff;
  border-color: transparent;
  box-shadow: 0 10px 28px rgba(103,80,236,0.16);
}

.products-header {
  margin-bottom: 28px;
}

.products-header h1 {
  font-size: 40px;
  margin-bottom: 18px;
  color: #111;
  font-weight: 900;
}

.products-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 30px;
}

.product-card {
  background: transparent;
  border-radius: 20px;
}

.card-inner {
  background: #e6e6e6;
  border-radius: 20px;
  padding: 26px 18px 28px;
  display: flex;
  flex-direction: column;
  align-items: center;
  min-height: 340px;
}

.product-image img {
  width: 150px;
  object-fit: contain;
  margin-bottom: 8px;
}

.image-emoji { font-size: 80px; margin-bottom: 8px; }

.product-info {
  width: 100%;
  text-align: center;
}

.product-name {
  font-size: 24px;
  font-weight: 800;
  margin: 8px 0 10px;
}

.price {
  font-size: 18px;
  font-weight: 800;
  margin-bottom: 12px;
}

.rating {
  display: flex;
  justify-content: center;
  gap: 6px;
  margin-bottom: 10px;
}

.star { font-size: 18px; color: #111; }

.code { font-size: 12px; color: #777; margin-bottom: 12px; }

.product-actions { display:flex; flex-direction:column; gap:12px; }

.btn-cart { background:#ffe600; border:2px solid #000; color:#000; padding:12px 16px; border-radius:10px; font-weight:700; cursor:pointer; }
.btn-details { background:#d93025; border:2px solid #b71c1c; color:#fff; padding:11px 16px; border-radius:10px; font-weight:700; cursor:pointer; }

@media (max-width: 1024px) {
  .products-grid { grid-template-columns: repeat(2, 1fr); }
}

@media (max-width: 640px) {
  .products-grid { grid-template-columns: repeat(1, 1fr); }
  .products-header h1 { font-size: 28px; }
}

@keyframes fadeIn { from { opacity:0; transform:translateY(20px) } to { opacity:1; transform:translateY(0) } }
</style>
