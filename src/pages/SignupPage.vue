<template>
  <div class="auth-page">
    <div class="auth-container">
      <div class="auth-box">
        <h2 class="auth-title">Create your Free Account</h2>

        <form @submit.prevent="submitSignup" class="auth-form">
          <label class="label">Full Name</label>
          <input v-model="form.name" type="text" placeholder="Enter your Full Name here" class="input" />

          <label class="label">Email</label>
          <input v-model="form.email" type="email" placeholder="Enter your Email here" class="input" />

          <label class="label">Password</label>
          <input v-model="form.password" type="password" placeholder="Enter your Password here" class="input" />

          <button class="btn-primary" type="submit">Create Account</button>
        </form>

        <p class="small">Already have a account? <a href="#" @click.prevent="toLogin">Log in</a></p>

        <div class="auth-or">- OR -</div>

        <div class="social-row">
          <button class="social-btn">Sign up with Google</button>
          <button class="social-btn">Sign up with GitHub</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive } from 'vue'
import { store } from '../store.js'

const form = reactive({ name: '', email: '', password: '' })

const submitSignup = () => {
  if (!form.name || !form.email || !form.password) {
    alert('Please complete all fields')
    return
  }

  // create user and log in
  const name = form.name.trim()
  const initials = name.split(' ').filter(Boolean).map(n => n[0].toUpperCase()).slice(0,2).join('') || name.slice(0,2).toUpperCase()
  const user = { name, email: form.email.trim(), initials }
  store.login(user)

  alert('Account created (mock)')
  form.name = ''
  form.email = ''
  form.password = ''
  store.currentPage = 'home'
}

const toLogin = () => {
  store.currentPage = 'login'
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
.small { text-align:center; margin-top:12px; color:#555 }
.auth-or { text-align:center; margin:18px 0; color:#666 }
.social-row { display:flex; gap:14px; justify-content:center }
.social-btn { background:#fff; border:1px solid #bbb; padding:10px 14px; border-radius:10px; cursor:pointer }

@media (max-width: 720px) {
  .auth-box { width: 100%; padding:20px }
}
</style>
