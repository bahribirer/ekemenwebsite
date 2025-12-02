<template>
  <section class="contact-section">
    <h2 class="title">Bizimle İletişime Geçin</h2>

    <div class="contact-grid">

      <!-- Mail -->
      <div class="contact-card">
        <div class="icon-wrap">
          <i class="pi pi-envelope"></i>
        </div>
        <h3>E-posta</h3>
        <p>info@gmgalbayrak.com</p>
      </div>

      <!-- Telefon -->
      <div class="contact-card">
        <div class="icon-wrap">
          <i class="pi pi-phone"></i>
        </div>
        <h3>Telefon</h3>
        <p>(+90) 212 235 29 34</p>
      </div>

      <!-- Çalışma Saatleri -->
      <div class="contact-card">
        <div class="icon-wrap">
          <i class="pi pi-clock"></i>
        </div>
        <h3>Çalışma Saatleri</h3>
        <p>09:00 – 19:00</p>
      </div>

    </div>
  </section>
</template>

<script setup></script>

<style scoped>
/* SECTION */
.contact-section {
  padding: 90px 8%;
  background: #f9f7f2; /* soft luxury beige */
  text-align: center;
  position: relative;
}

/* Gold glow background accent */
.contact-section::before {
  content: "";
  position: absolute;
  top: -120px;
  left: -80px;
  width: 380px;
  height: 380px;
  background: radial-gradient(circle,
    rgba(201,162,75,0.22),
    rgba(255,255,255,0) 70%
  );
  filter: blur(65px);
  z-index: 0;
}

.title {
  font-size: 2.4rem;
  font-weight: 800;
  margin-bottom: 55px;
  color: #1c1c1c;
  letter-spacing: 0.5px;
  z-index: 2;
  position: relative;
}

/* GRID */
.contact-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 32px;
  z-index: 2;
  position: relative;
}

/* ----- CARD ----- */
.contact-card {
  padding: 45px 30px;
  background: rgba(255,255,255,0.75);
  backdrop-filter: blur(14px);
  border-radius: 18px;

  border: 1px solid rgba(0,0,0,0.04);
  box-shadow: 0 14px 40px rgba(0,0,0,0.06);

  transition: 0.35s ease;
  position: relative;
}

/* Hover */
.contact-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 22px 46px rgba(0,0,0,0.12);
  border-color: rgba(201,162,75,0.35);
}

/* ICON FRAME */
.icon-wrap {
  width: 62px;
  height: 62px;
  border-radius: 16px;

  background: rgba(201,162,75,0.12);
  border: 1px solid rgba(201,162,75,0.3);
  display: flex;
  align-items: center;
  justify-content: center;

  margin: 0 auto 18px;
  transition: 0.3s ease;
}

/* Icon styling */
.icon-wrap i {
  font-size: 1.9rem;
  color: #c9a24b;
}

.contact-card:hover .icon-wrap {
  background: rgba(201,162,75,0.22);
  border-color: rgba(201,162,75,0.5);
}

/* TEXT */
.contact-card h3 {
  font-size: 1.25rem;
  font-weight: 700;
  color: #1e1e1e;
  margin-bottom: 8px;
}

.contact-card p {
  font-size: 1rem;
  color: #555;
}
</style>
