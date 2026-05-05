<template>
  <div class="auth-page">
    <div class="auth-container">
      <div class="auth-box">
        <h2 class="auth-title">LOG IN to your Account</h2>

        <form @submit.prevent="submitLogin" class="auth-form">
          <label class="label">Email</label>
          <input v-model="form.email" type="email" placeholder="Enter your Email here" class="input" />

          <label class="label">Password</label>
          <input v-model="form.password" type="password" placeholder="Enter your Password here" class="input" />

          <button class="btn-primary" type="submit">LOG IN</button>
        </form>

        <div class="auth-or">- OR -</div>

        <div class="social-row">
          <button class="social-btn">Signin with Google</button>
          <button class="social-btn">Signin with GitHub</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive } from 'vue'
import { store } from '../store.js'

const form = reactive({ email: '', password: '' })

const submitLogin = () => {
  if (!form.email || !form.password) {
    alert('Please fill email and password')
    return
  }

  // If a user already exists in store and email matches, reuse it
  if (store.user && store.user.email === form.email) {
    store.login(store.user)
  } else {
    // derive simple name and initials from email local part
    const local = form.email.split('@')[0]
    const parts = local.split(/[\.\-_]/).filter(Boolean)
    const name = parts.map(p => p.charAt(0).toUpperCase() + p.slice(1)).join(' ') || local
    const initials = (parts.length >= 2)
      ? (parts[0][0] + parts[1][0]).toUpperCase()
      : (parts[0] || local).slice(0,2).toUpperCase()
    const user = { name, email: form.email, initials }
    store.login(user)
  }

  alert('Logged in (mock)')
  form.email = ''
  form.password = ''
  store.currentPage = 'home'
}
</script>

<style scoped>
.auth-page { padding: 40px 20px; }
.auth-container { max-width: 920px; margin: 0 auto; display:flex; justify-content:center }
.auth-box { width: 640px; background: #e6e6e6; border: 1px solid #cfcfcf; padding: 36px; border-radius: 4px; }
.auth-title { text-align:center; font-weight:800; margin-bottom: 24px }
.auth-form { display:flex; flex-direction:column; gap:14px }
.label { font-size:13px; color:#555 }
.input { padding: 12px 14px; border-radius: 14px; border: none; background: #d6d6d6; outline: none }
.btn-primary { background: #ffeb3b; border: 2px solid #000; color: #000; padding: 12px 18px; border-radius: 8px; font-weight:800; cursor:pointer; margin-top:10px }
.auth-or { text-align:center; margin:18px 0; color:#666 }
.social-row { display:flex; gap:14px; justify-content:center }
.social-btn { background:#fff; border:1px solid #bbb; padding:10px 14px; border-radius:10px; cursor:pointer }

@media (max-width: 720px) {
  .auth-box { width: 100%; padding:20px }
}
</style>
