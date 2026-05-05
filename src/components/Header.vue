<template>
  <header class="header">
    <div class="header-container">
      <div class="logo" @click="goHome" style="cursor: pointer;">
        <img :src="logoImage" alt="LapTopia logo" class="logo-icon" />
        <span class="logo-text">LapTopia</span>
      </div>

      <nav class="nav">
        <button @click="goPage('home')" :class="{ active: store.currentPage === 'home' }" class="nav-link">Home</button>
        <button @click="goPage('cart')" :class="{ active: store.currentPage === 'cart' }" class="nav-link">Cart</button>
        <button @click="goPage('products')" :class="{ active: store.currentPage === 'products' }" class="nav-link">Product</button>
        <button @click="goPage('contact')" :class="{ active: store.currentPage === 'contact' }" class="nav-link">Contact Us</button>
      </nav>

      <div class="header-actions">
        <div class="search-box">
          <input 
            v-model="searchInput"
            type="text"
            placeholder="Search our Product"
            @keyup.enter="performSearch"
            @focus="showSearchPlaceholder = true"
            @blur="showSearchPlaceholder = false"
            class="search-input"
          >
          <button @click="performSearch" class="btn-search-icon">🔍</button>
        </div>

        <div class="auth-area">
          <template v-if="store.loggedIn && store.user">
            <div class="profile-wrapper">
              <button class="avatar-btn" @click="toggleProfile">
                {{ store.user.initials }}
              </button>
              <div v-if="showProfile" class="profile-menu">
                <div class="menu-item">Signed in as <strong>{{ store.user.name }}</strong></div>
                <button class="menu-item btn-logout" @click="logout">Log out</button>
              </div>
            </div>
          </template>
          <template v-else>
            <div class="auth-buttons">
              <button class="btn-login" @click="goLogin">LOG IN</button>
              <button class="btn-signup" @click="goSignup">SIGN UP</button>
            </div>
          </template>
        </div>
      </div>
    </div>
  </header>
</template>

<script setup>
import { ref } from 'vue'
import { store } from '../store'
import logoImage from '../assets/logo.png'

const searchInput = ref('')
const showSearchPlaceholder = ref(false)

const goPage = (page) => {
  store.currentPage = page
}

const goHome = () => {
  store.currentPage = 'home'
  store.searchQuery = ''
}

const performSearch = () => {
  const query = searchInput.value.trim()
  if (query.length > 0) {
    store.performSearch(query)
    searchInput.value = ''
  }
}

const goLogin = () => {
  // placeholder behaviour: could open modal or navigate to login page
  store.currentPage = 'login'
}

const goSignup = () => {
  store.currentPage = 'signup'
}

const showProfile = ref(false)

const toggleProfile = () => {
  showProfile.value = !showProfile.value
}

const logout = () => {
  store.logout()
  showProfile.value = false
}
</script>

<style scoped>
.header {
  background: transparent;
  padding: 18px 0;
  position: sticky;
  top: 12px;
  z-index: 100;
}

@keyframes slideDown {
  from {
    transform: translateY(-100%);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

.header-container {
  max-width: 1240px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 22px;
  gap: 20px;
  background: linear-gradient(90deg, #efefef 0%, #bdbdbd 50%, #8a8a8a 100%);
  border-radius: 40px;
  box-shadow: 0 6px 18px rgba(0,0,0,0.18);
}

.logo {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 24px;
  font-weight: bold;
  color: #fff;
  transition: all 0.3s ease;
  white-space: nowrap;
}

.logo:hover {
  transform: scale(1.05);
}

.logo-icon {
  width: 32px;
  height: 32px;
  object-fit: contain;
  animation: bounce 2s ease-in-out infinite;
}

@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-8px); }
}

.logo-text {
  background: linear-gradient(90deg, #000000 0%, #323232 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  letter-spacing: 1px;
}

.nav {
  display: flex;
  gap: 18px;
  flex: 1;
  justify-content: center;
  align-items: center;
}

.nav-link {
  background: transparent;
  border: none;
  color: #fff;
  padding: 8px 14px;
  border-radius: 18px;
  cursor: pointer;
  font-size: 15px;
  font-weight: 700;
  transition: all 0.18s ease;
  text-decoration: none;
  white-space: nowrap;
  color: rgba(0,0,0,0.65);
}

.nav-link:hover {
  transform: translateY(-3px);
  color: rgba(0,0,0,0.9);
}

.nav-link.active {
  background: rgba(255,255,255,0.95);
  color: #111;
  padding: 8px 18px;
}

.header-actions {
  display: flex;
  gap: 12px;
  align-items: center;
}

.search-box {
  display: flex;
  align-items: center;
  background: #fff;
  border-radius: 22px;
  padding: 6px 12px;
  transition: all 0.18s ease;
  min-width: 320px;
  box-shadow: 0 4px 14px rgba(0,0,0,0.08);
}

.search-box:focus-within {
  transform: translateY(-2px);
  box-shadow: 0 8px 32px rgba(0,0,0,0.12);
}

.search-input {
  flex: 1;
  background: transparent;
  border: none;
  outline: none;
  color: #333;
  font-size: 14px;
  padding: 6px 8px;
}

.search-input::placeholder {
  color: rgba(255, 255, 255, 0.7);
}

.search-input::-webkit-input-placeholder {
  color: rgba(255, 255, 255, 0.7);
}

.btn-search-icon {
  background: transparent;
  border: none;
  color: #666;
  font-size: 16px;
  cursor: pointer;
  transition: all 0.18s ease;
  padding: 6px;
  margin-left: 6px;
}

.btn-search-icon:hover { color: #333 }

.auth-buttons { display:flex; gap:8px; align-items:center }

.auth-area { display:flex; align-items:center }

.profile-wrapper { position:relative }

.avatar-btn {
  width:40px; height:40px; border-radius:50%; background:#111; color:#fff; border:none; font-weight:800; cursor:pointer; display:inline-flex; align-items:center; justify-content:center;
}

.profile-menu { position:absolute; right:0; top:48px; background:#fff; border-radius:8px; box-shadow:0 8px 24px rgba(0,0,0,0.12); padding:8px; min-width:180px }
.profile-menu .menu-item { padding:8px 10px; font-size:14px; color:#333 }
.profile-menu .btn-logout { width:100%; background:#eee; border:none; padding:8px; border-radius:6px; cursor:pointer; font-weight:700 }

.btn-login {
  background: #111;
  color: #fff;
  padding: 8px 14px;
  border-radius: 20px;
  border: none;
  font-weight: 800;
  cursor: pointer;
}

.btn-signup {
  background: #fff;
  color: #111;
  padding: 8px 14px;
  border-radius: 20px;
  border: 2px solid rgba(0,0,0,0.06);
  font-weight: 800;
  cursor: pointer;
}

.cart-badge {
  display: none;
}

@keyframes pulse {
  0%, 100% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.2);
  }
}

@media (max-width: 1024px) {
  .header-container {
    gap: 20px;
  }

  .search-box {
    min-width: 180px;
  }

  .nav-link {
    font-size: 13px;
    padding: 8px 15px;
  }
}

@media (max-width: 768px) {
  .header-container {
    flex-wrap: wrap;
    gap: 15px;
  }

  .nav {
    order: 3;
    width: 100%;
    gap: 10px;
  }

  .nav-link {
    padding: 8px 12px;
    font-size: 12px;
    flex: 1;
  }

  .search-box {
    min-width: auto;
    flex: 1;
    order: 2;
  }

  .header-actions {
    order: 1;
    width: 100%;
  }
}
</style>
