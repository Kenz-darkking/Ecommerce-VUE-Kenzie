<template>
  <div class="payment-page">
    <div class="payment-container">
      <div class="shopping-summary">
        <button class="back-btn" @click="store.currentPage = 'cart'">← Shopping Continue</button>

        <h2>Shopping cart</h2>
        <p>You have {{ store.getCartCount() }} item(s) in your cart</p>

        <div class="cart-items-list">
          <div class="cart-item" v-for="item in store.cartItems" :key="item.id">
            <img :src="item.imageSrc || laptop" alt="item" />
            <div class="meta">
              <h4>{{ item.name }}</h4>
              <p class="desc">{{ item.description }}</p>
            </div>
            <div class="qty">x{{ item.quantity }}</div>
            <div class="price">Rp {{ formatPrice(item.price * item.quantity) }}</div>
          </div>
        </div>
      </div>

      <div class="payment-panel">
        <h3>PAYMENT</h3>
        <div class="card-types">
          <div class="chip">gopay</div>
          <div class="chip">OVO</div>
          <div class="chip">DANA</div>
        </div>

        <label>Name</label>
        <input v-model="form.name" placeholder="Name" />

        <label>Address</label>
        <input v-model="form.address" placeholder="Address" />

        <label>Birth</label>
        <input v-model="form.birth" placeholder="mm/yy" />

        <div class="summary-rows">
          <div class="row"><span>Subtotal</span><span>Rp {{ formatPrice(store.getCartTotal()) }}</span></div>
          <div class="row"><span>Shipping</span><span>Rp {{ formatPrice(50000) }}</span></div>
          <div class="row total"><span>Total (inc.)</span><span>Rp {{ formatPrice(store.getCartTotal() + 50000 + Math.floor(store.getCartTotal()*0.1)) }}</span></div>
        </div>

        <div class="checkout-actions">
          <button class="btn-total">Rp {{ formatPrice(store.getCartTotal() + 50000 + Math.floor(store.getCartTotal()*0.1)) }}</button>
          <button class="btn-checkout" @click="confirmPayment">Checkout →</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive } from 'vue'
import { store } from '../store.js'
import laptop from '../assets/Laptop.jpeg'

const form = reactive({ name: '', address: '', birth: '' })

const formatPrice = (price) => new Intl.NumberFormat('id-ID').format(price)

const confirmPayment = () => {
  if (!form.name || !form.address) {
    alert('Please fill name and address')
    return
  }
  // simple mocked flow
  alert('Payment successful! Thank you for your purchase.')
  store.clearCart()
  store.currentPage = 'home'
}
</script>

<style scoped>
.payment-page { padding: 40px 20px; }
.payment-container { max-width: 1200px; margin: 0 auto; display: grid; grid-template-columns: 1fr 380px; gap: 24px; }
.shopping-summary { background: #fff; padding:20px; border-radius:8px; box-shadow:0 8px 24px rgba(0,0,0,0.06); }
.back-btn { background:none; border:none; color:#333; margin-bottom:12px; cursor:pointer; }
.cart-items-list { margin-top:12px; display:flex; flex-direction:column; gap:12px; }
.cart-item { display:flex; align-items:center; gap:12px; padding:12px; border-radius:8px; background:#f7f7f7; }
.cart-item img { width:72px; height:56px; object-fit:cover; border-radius:6px; }
.cart-item .meta { flex:1 }
.payment-panel { background: linear-gradient(180deg,#6b6bde,#8c6bd9); color:#fff; padding:20px; border-radius:12px; }
.payment-panel h3 { margin:0 0 12px 0 }
.card-types { display:flex; gap:8px; margin-bottom:12px }
.chip { background:rgba(255,255,255,0.15); padding:8px 10px; border-radius:8px; font-weight:700 }
.payment-panel label { display:block; margin-top:8px; font-size:13px }
.payment-panel input { width:100%; padding:10px; margin-top:6px; border-radius:8px; border:none; }
.summary-rows { margin-top:12px; }
.summary-rows .row { display:flex; justify-content:space-between; margin-bottom:8px }
.summary-rows .total { font-weight:800 }
.checkout-actions { display:flex; gap:8px; margin-top:12px }
.btn-total { flex:1; background:#24d39f; border:none; color:#fff; padding:10px; border-radius:8px }
.btn-checkout { background:#fff; color:#333; padding:10px 12px; border-radius:8px; border:none; font-weight:700 }

@media (max-width: 900px) { .payment-container { grid-template-columns: 1fr; } }
</style>
