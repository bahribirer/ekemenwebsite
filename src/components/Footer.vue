<template>
  <footer class="footer">
    <div class="footer-content">

      <!-- LOGO & BRAND -->
      <div class="logo-area">
        <div class="logo-glow"></div>
        <img src="/images/ek2.png" alt="Ekemen Reality" />
        <p class="brand">Ekemen Reality</p>
      </div>

      <!-- GOLD DIVIDER -->
      <div class="gold-line"></div>

      <!-- FOOTER TEXT -->
      <p class="address">
        İstanbul’un önde gelen ilçelerinde profesyonel portföy yönetimi ve yatırım danışmanlığı.
      </p>

      <!-- COPYRIGHT -->
      <p class="copy">
        © {{ currentYear }} Ekemen Reality • Tüm Hakları Saklıdır
      </p>
    </div>
  </footer>
</template>

<script setup>
const currentYear = new Date().getFullYear();
</script>

<style scoped>
/* =========================== */
/*         FOOTER AREA         */
/* =========================== */

.footer {
  background: #0f0f0f;
  color: #d6d6d6;
  padding: 85px 0 55px;
  text-align: center;
  position: relative;
  overflow: hidden;
}

/* Luxury radial glow */
.footer::before {
  content: "";
  position: absolute;
  top: -140px;
  left: 50%;
  transform: translateX(-50%);
  width: 520px;
  height: 520px;
  background: radial-gradient(circle,
      rgba(201, 162, 75, 0.22),
      rgba(255, 255, 255, 0)
  );
  filter: blur(75px);
  z-index: 0;
}

.footer-content {
  position: relative;
  z-index: 3;
  width: 90%;
  max-width: 920px;
  margin: auto;
}

/* =========================== */
/*        LOGO & BRAND         */
/* =========================== */

.logo-area {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 14px;
  position: relative;
}

/* Soft spotlight behind logo */
.logo-glow {
  position: absolute;
  width: 180px;
  height: 180px;
  background: radial-gradient(circle,
      rgba(255,255,255,0.12),
      rgba(255,255,255,0)
  );
  filter: blur(25px);
  top: -10px;
  z-index: 1;
}

.logo-area img {
  height: 72px;
  filter: brightness(0.95);
  position: relative;
  z-index: 2;
}

.brand {
  font-size: 1.45rem;
  font-weight: 700;
  color: #d8b566;
  letter-spacing: 0.6px;
  text-transform: uppercase;
  margin-top: 6px;
}

/* =========================== */
/*         GOLD DIVIDER        */
/* =========================== */

.gold-line {
  width: 130px;
  height: 2px;
  margin: 35px auto;
  background: linear-gradient(
    90deg,
    rgba(0,0,0,0),
    #c9a24b,
    rgba(0,0,0,0)
  );
  opacity: 0.9;
}

/* =========================== */
/*         FOOTER TEXT         */
/* =========================== */

.address {
  max-width: 660px;
  margin: 0 auto 45px;
  font-size: 1.05rem;
  color: #c2c2c2;
  line-height: 1.75;
}

/* =========================== */
/*         COPYRIGHT           */
/* =========================== */

.copy {
  font-size: 0.92rem;
  color: #8a8a8a;
  letter-spacing: 0.3px;
}

/* =========================== */
/*        RESPONSIVE           */
/* =========================== */

@media (max-width: 720px) {
  .logo-area img {
    height: 58px;
  }
  .brand {
    font-size: 1.2rem;
  }
  .address {
    font-size: 0.95rem;
  }
}
</style>
