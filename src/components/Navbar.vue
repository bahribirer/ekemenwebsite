<template>
  <header class="navbar">
    <div class="nav-wrapper">

      <!-- LOGO -->
      <div class="nav-logo">
        <img src="/images/ek2.png" alt="Ekemen Reality" />
      </div>

      <!-- DESKTOP MENU -->
      <nav class="nav-menu" :class="{ open: isOpen }">
        <a href="/" class="nav-item">Ana Sayfa</a>
        <a href="#subeler" class="nav-item">Şubeler</a>
        <a href="#iletisim" class="nav-item contact-btn">İletişim</a>
      </nav>

      <!-- MOBILE BUTTON -->
      <button class="hamburger" @click="toggleMenu">
        <i class="pi" :class="isOpen ? 'pi-times' : 'pi-bars'"></i>
      </button>
    </div>
  </header>
</template>

<script setup>
import { ref } from 'vue'
const isOpen = ref(false)
const toggleMenu = () => (isOpen.value = !isOpen.value)
</script>

<style scoped>
/* ===================================== */
/*               NAVBAR                   */
/* ===================================== */
.navbar {
  width: 100%;
  background: #f7f6f3;  /* ★ Premium soft stone */
  padding: 16px 0;
  border-bottom: 1px solid rgba(0, 0, 0, 0.05);
  position: sticky;
  top: 0;
  z-index: 100;
  backdrop-filter: blur(10px);
}

/* WRAPPER */
.nav-wrapper {
  width: 90%;
  max-width: 1400px;
  margin: auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

/* LOGO */
.nav-logo img {
  height: 66px;
  object-fit: contain;
  transition: 0.25s ease;
  filter: drop-shadow(0px 2px 3px rgba(0,0,0,0.07));
}

.nav-logo img:hover {
  transform: scale(1.03);
}

/* ===================================== */
/*               MENU                     */
/* ===================================== */
.nav-menu {
  display: flex;
  align-items: center;
  gap: 38px;
}

.nav-item {
  font-size: 1.07rem;
  font-weight: 600;
  color: #1d1d1d;   /* ★ Premium charcoal */
  position: relative;
  transition: 0.3s ease;
  letter-spacing: 0.2px;
}

/* Altın underline (premium minimalist) */
.nav-item::after {
  content: "";
  position: absolute;
  left: 0;
  bottom: -6px;
  width: 0%;
  height: 2px;
  background: #c5a46d; /* ★ Premium gold */
  transition: width 0.3s ease;
}

.nav-item:hover {
  color: #c5a46d;
}

.nav-item:hover::after {
  width: 100%;
}

/* CONTACT BUTTON */
.contact-btn {
  padding: 9px 20px;
  background: #c5a46d;   /* ★ softer gold */
  color: #fff !important;
  border-radius: 7px;
  transition: 0.3s ease;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}

.contact-btn:hover {
  background: #b08d56;  /* ★ darker premium gold */
  transform: translateY(-2px);
  box-shadow: 0 10px 20px rgba(0,0,0,0.15);
}

/* ===================================== */
/*               MOBILE                   */
/* ===================================== */
.hamburger {
  display: none;
  background: none;
  border: none;
  font-size: 2.1rem;
  cursor: pointer;
  color: #1d1d1d;
}

@media (max-width: 900px) {
  .nav-menu {
    position: absolute;
    top: 82px;
    right: 0;
    width: 260px;
    padding: 30px 28px;
    background: #ffffff;
    border-left: 1px solid #ececec;
    border-bottom: 1px solid #ececec;
    box-shadow: -4px 4px 20px rgba(0,0,0,0.1);
    border-radius: 0 0 0 14px;
    flex-direction: column;
    align-items: flex-start;
    gap: 22px;
    display: none;
    animation: fadeIn 0.3s ease forwards;
  }

  .nav-menu.open {
    display: flex;
  }

  .hamburger {
    display: block;
  }

  .contact-btn {
    width: 100%;
    text-align: center;
  }
}

/* Fade Animation */
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(-10px); }
  to   { opacity: 1; transform: translateY(0); }
}
</style>
