<template>
  <div class="contact-page">
    <div class="contact-wrapper">
      <div class="contact-left">
        <h1 class="title">Contact Us</h1>

        <form @submit.prevent="submitForm" class="contact-form">
          <div class="field">
            <label class="field-label">Full Name</label>
            <input v-model="form.name" class="input-underline" placeholder="Enter your Full Name here" />
          </div>

          <div class="field">
            <label class="field-label">E-mail</label>
            <input v-model="form.email" class="input-underline" placeholder="Enter your Email here" />
          </div>

          <div class="field">
            <label class="field-label">Message</label>
            <textarea v-model="form.message" class="input-underline textarea" placeholder="Message"></textarea>
          </div>

          <div class="actions">
            <button class="btn-contact" type="submit">Contact Us</button>
          </div>
        </form>
      </div>

      <aside class="contact-right">
        <div class="info-block">
          <h3>Contact</h3>
          <p>lorem ipsum.kenz</p>
        </div>

        <div class="info-block">
          <h3>Based in</h3>
          <p>konoha</p>
        </div>

        <div class="socials">
          <a href="#" class="social">📘</a>
          <a href="#" class="social">📸</a>
          <a href="#" class="social">🐦</a>
        </div>
      </aside>
    </div>
  </div>
</template>

<script setup>
import { reactive } from 'vue'
import { store } from '../store.js'

const form = reactive({ name: '', email: '', message: '' })

const submitForm = () => {
  if (!form.name || !form.email || !form.message) {
    alert('Please complete all fields')
    return
  }
  alert('Message sent — thank you!')
  form.name = ''
  form.email = ''
  form.message = ''
  store.currentPage = 'home'
}
</script>

<style scoped>
.contact-page { padding: 56px 20px 80px; }
.contact-wrapper { max-width: 1200px; margin: 0 auto; display: grid; grid-template-columns: 1fr 360px; gap: 60px; align-items: start; }
.contact-left { background: transparent; }
.title { font-size: 88px; font-weight: 800; margin: 6px 0 28px; color: #111; line-height: 1; }
.contact-form { max-width: 720px; }
.field { margin-bottom: 26px; }
.field-label { display: block; font-size: 13px; color: #8b8b8b; margin-bottom: 8px; text-align: center; }
.input-underline { width: 100%; padding: 10px 6px; border: none; border-bottom: 2px solid #d1d1d1; margin-bottom: 6px; font-size: 16px; background: transparent; outline: none; color: #222; }
.input-underline::placeholder { color: #9a9a9a; }
.textarea { min-height: 140px; resize: vertical; border-bottom: 2px solid #d1d1d1; padding: 12px 6px; }
.actions { margin-top: 18px; }
.btn-contact { background: #000; color: #8b79ff; padding: 12px 30px; border-radius: 28px; border: none; font-weight: 800; cursor: pointer; box-shadow: 0 8px 20px rgba(0,0,0,0.08); }
.btn-contact:hover { transform: translateY(-3px); }
.contact-right { display: flex; flex-direction: column; gap: 28px; justify-content: flex-start; align-items: flex-start; padding-top: 18px }
.info-block h3 { margin: 0 0 8px; font-size: 16px; color: #111; font-weight: 800 }
.info-block p { margin: 0; color: #777; }
.socials { display:flex; gap:14px; margin-top:6px }
.social { display:inline-flex; width:42px; height:42px; align-items:center; justify-content:center; border-radius:50%; background:#111; color:#fff; text-decoration:none; box-shadow: 0 6px 18px rgba(0,0,0,0.08); }

@media (max-width: 980px) {
  .contact-wrapper { grid-template-columns: 1fr; }
  .title { font-size: 48px }
  .contact-right { order: 2 }
}

</style>
