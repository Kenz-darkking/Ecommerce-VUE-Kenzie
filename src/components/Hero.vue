<template>
  <section class="hero">
    <div class="hero-wrapper">
      <!-- Top Section: Upgrade Your PC -->
      <div class="upgrade-section">
        <span class="quote">"Upgrade Your</span>
        <span class="highlight-pc">
          P<span class="productivity-typewriter">roductivity</span>
          <span class="pc-cursor">|"</span>
        </span>
      </div>

      <div class="top-divider"></div>

      <!-- Main Content Box -->
      <div class="content-box">
        <!-- Left: Laptop Image -->
        <div class="laptop-section">
          <div class="laptop-visual">
            <div class="laptop-image">
              <img :src="laptop" alt="Laptop" />
            </div>
            <div class="floating-device phone">📱</div>
            <div class="floating-device tablet">📱</div>
          </div>
        </div>

        <!-- Right: Content -->
        <div class="content-section floating-copy">
          <div class="headline-stack">
            <span class="line line-1">Ultimate</span>
            <span class="line line-2">Performance</span>
            <span class="line line-3">Live Here!</span>
          </div>
          <p class="description">LapTopia always good and trusted</p>
        </div>
      </div>

      <!-- Button Section -->
      <div class="button-section">
        <button class="btn-shop-now" @click="goToProducts">
          SHOP NOW!
        </button>
      </div>

      <div class="middle-divider"></div>

      <!-- Features Section -->
      <div class="features-section">
        <div class="feature">
          <span class="feature-icon">📱</span>
          <span class="feature-text">Long Battery Life</span>
        </div>
        <div class="feature-separator">⚡</div>
        <div class="feature">
          <span class="feature-icon">⚡</span>
          <span class="feature-text">High Performance</span>
        </div>
        <div class="feature-separator">📱</div>
        <div class="feature">
          <span class="feature-icon">🖥️</span>
          <span class="feature-text">Stunning Display</span>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { store } from '../store'
import laptop from '../assets/Laptop.jpeg'

const goToProducts = () => {
  store.currentPage = 'products'
}
</script>

<style scoped>
.hero {
  background: linear-gradient(135deg, #f5f5f5 0%, #fff 100%);
  padding: 40px 20px;
  position: relative;
}

.hero-wrapper {
  max-width: 1200px;
  margin: 0 auto;
  border: none;
  border-radius: 8px;
  padding: 50px 30px;
  background: #fff;
  position: relative;
}

/* Top Section */
.upgrade-section {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding-bottom: 15px;
  margin-bottom: 10px;
  font-size: 36px;
  font-weight: 700;
  text-align: center;
}

.quote {
  color: #000;
  font-size: 36px;
  font-weight: 700;
}

.highlight-pc {
  color: #ffcc00;
  font-size: 44px;
  font-weight: 900;
  text-shadow: 2px 2px 0px #000;
  letter-spacing: 2px;
  display: inline-flex;
  align-items: baseline;
  white-space: nowrap;
}

.productivity-typewriter {
  display: inline-block;
  overflow: hidden;
  white-space: nowrap;
  vertical-align: bottom;
  max-width: 0;
  animation: productivityTypingLoop 4s steps(12, end) infinite 0.2s;
}

.pc-cursor {
  display: inline-block;
  margin-left: 2px;
  animation: blink 1s infinite;
}

.top-divider {
  border-bottom: none;
  margin: 10px 0 15px 0;
}

/* Main Content Box */
.content-box {
  display: grid;
  grid-template-columns: 1fr 1.2fr;
  gap: 40px;
  align-items: center;
  padding: 10px 10px 30px 10px;
  border: none;
  border-radius: 6px;
  background: transparent;
  min-height: 320px;
}

/* Laptop Section */
.laptop-section {
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
}

.laptop-visual {
  position: relative;
  width: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
}

.laptop-image {
  width: 420px;
  height: 260px;
  background: linear-gradient(135deg, #f0f0f0 0%, #e0e0e0 100%);
  border-radius: 8px;
  display: flex;
  justify-content: center;
  align-items: center;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.15);
  overflow: hidden;
  position: relative;
}

.laptop-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.floating-device {
  position: absolute;
  font-size: 32px;
  animation: float 3s ease-in-out infinite;
}

.phone {
  top: -15px;
  right: 20px;
  animation-delay: 0s;
}

.tablet {
  bottom: -10px;
  left: 10px;
  font-size: 28px;
  animation-delay: 1s;
}

@keyframes float {
  0%, 100% { transform: translateY(0px); }
  50% { transform: translateY(-15px); }
}

/* Content Section */
.content-section {
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.floating-copy {
  animation: subtleFloat 4s ease-in-out infinite;
}

.headline-stack {
  display: flex;
  flex-direction: column;
  gap: 6px;
  align-items: center;
}

.line {
  display: block;
  font-size: 64px;
  font-weight: 900;
  color: #000;
  line-height: 1.05;
  border-right: none;
  animation: none;
}

@keyframes blink {
  0%, 49% { border-right-color: #000; }
  50%, 100% { border-right-color: transparent; }
}

@keyframes productivityTypingLoop {
  0% {
    max-width: 0;
  }
  45% {
    max-width: 11ch;
  }
  70% {
    max-width: 11ch;
  }
  100% {
    max-width: 0;
  }
}

@keyframes subtleFloat {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-8px); }
}

.description {
  font-size: 16px;
  color: #333;
  margin: 10px 0 0 0;
  font-weight: 500;
}

/* Button Section */
.button-section {
  display: flex;
  justify-content: center;
  padding: 30px 0 10px 0;
}

.btn-shop-now {
  background: #ffeb3b;
  color: #000;
  border: 2px solid #000;
  padding: 10px 22px;
  font-size: 14px;
  font-weight: 900;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.15s ease;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  box-shadow: 0 6px 0 rgba(0, 0, 0, 0.08);
}

.btn-shop-now:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 0 rgba(0, 0, 0, 0.08);
}

/* Dividers */
.middle-divider {
  display: none;
}

/* Features Section */
.features-section {
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 18px 0;
}

.features-bar {
  display: inline-flex;
  gap: 18px;
  align-items: center;
  background: #f3eefe;
  padding: 10px 18px;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(15, 15, 20, 0.04);
}

.feature {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 6px 8px;
  border-radius: 4px;
  font-size: 13px;
  font-weight: 600;
  color: #333;
  white-space: nowrap;
}

.feature-separator {
  display: none;
}

.feature-icon {
  font-size: 14px;
}

.feature-icon {
  font-size: 16px;
}

.feature-separator {
  font-size: 18px;
  opacity: 0.5;
}

@media (max-width: 1024px) {
  .content-box {
    grid-template-columns: 1fr;
    gap: 20px;
    min-height: auto;
  }

  .line {
    font-size: 36px;
  }

  .highlight-pc {
    font-size: 30px;
  }
}

@media (max-width: 768px) {
  .hero-wrapper {
    padding: 15px;
  }

  .upgrade-section {
    font-size: 28px;
  }

  .highlight-pc {
    font-size: 34px;
  }

  .content-box {
    padding: 15px;
  }

  .line {
    font-size: 28px;
  }

  .features-section {
    gap: 8px;
    padding: 10px 0;
  }

  .feature {
    font-size: 12px;
    padding: 6px 12px;
  }
}
</style>
