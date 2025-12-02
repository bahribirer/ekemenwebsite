<template>
  <section class="modern-hero">

    <!-- Left text -->
    <div class="left">
      <div class="label">EKEMEN REALITY</div>

      <h1 class="title">
        İstanbul'da  
        <span>Premium Emlak Danışmanlığı</span>
      </h1>

      <p class="subtitle">
        Güvenilir yatırım fırsatları, seçilmiş portföyler ve 20 yıllık profesyonel danışmanlık deneyimi.
      </p>

      <a
        class="cta"
        href="https://everestistanbul.sahibinden.com"
        target="_blank"
      >
        İlanlarımızı İncele
        <i class="pi pi-arrow-right"></i>
      </a>
    </div>

    <!-- Right image -->
    <div class="right">
      <div class="hero-img">
        <div class="gradient"></div>
        <img src="/images/ekemen2.jpg" alt="Ekemen Reality" />
      </div>
    </div>

  </section>
</template>

<style scoped>
/* ============================= */
/*        CONTAINER LAYOUT       */
/* ============================= */
.modern-hero {
  width: 100%;
  min-height: 650px;
  padding: 90px 8%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 60px;
  background: #f7f6f3;     /* ★ Soft stone background */
  position: relative;
  overflow: hidden;
}

/* Soft gold glow background */
.modern-hero::before {
  content: "";
  position: absolute;
  top: -140px;
  right: -120px;
  width: 460px;
  height: 460px;
  background: radial-gradient(circle, rgba(197,164,109,0.28) 0%, rgba(255,255,255,0) 70%);
  filter: blur(65px);
  z-index: 0;
}

/* ============================= */
/*        LEFT TEXT AREA         */
/* ============================= */
.left {
  width: 45%;
  z-index: 2;
}

/* Label */
.label {
  display: inline-block;
  padding: 8px 18px;
  font-size: 0.85rem;
  font-weight: 700;
  letter-spacing: 1px;
  color: #b08d56;    /* ★ Softer gold */
  border: 1px solid rgba(176,141,86,0.35);
  border-radius: 50px;
  background: rgba(255,255,255,0.35); /* Daha soft */
  backdrop-filter: blur(10px);
  margin-bottom: 18px;
}

/* Title */
.title {
  font-size: 3.1rem;
  font-weight: 800;
  line-height: 1.2;
  color: #1c1c1c;     /* ★ Premium charcoal */
  margin-bottom: 18px;
}

.title span {
  color: #1a1a1a;
  display: block;
}

/* Subtitle */
.subtitle {
  font-size: 1.15rem;
  color: #5a5a5a;    /* ★ Soft graphite */
  line-height: 1.65;
  max-width: 440px;
  margin-bottom: 32px;
}

/* CTA */
.cta {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 15px 32px;
  background: #c5a46d;      /* ★ Softer gold */
  color: white;
  border-radius: 10px;
  font-size: 1.05rem;
  font-weight: 600;
  text-decoration: none;
  box-shadow: 0 4px 12px rgba(0,0,0,0.12);
  transition: 0.3s ease;
}

.cta:hover {
  transform: translateY(-4px);
  background: #b08d56;   /* ★ Darker elegant gold */
  box-shadow: 0 12px 26px rgba(0,0,0,0.18);
}

/* ============================= */
/*        RIGHT IMAGE AREA       */
/* ============================= */
.right {
  width: 50%;
  z-index: 2;
}

.hero-img {
  width: 100%;
  height: 460px;
  border-radius: 22px;
  overflow: hidden;
  position: relative;
  box-shadow:
    0 28px 60px rgba(0,0,0,0.22),
    0 8px 16px rgba(0,0,0,0.12);
  transition: 0.45s ease;
  background: #e9e7e2; /* ★ Soft frame background */
}

.hero-img:hover {
  transform: translateY(-6px);
}

/* Soft cinematic gradient */
.gradient {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to bottom right,
    rgba(0,0,0,0.0),
    rgba(0,0,0,0.22)
  );
  z-index: 4;
  pointer-events: none;
}

.hero-img img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
  transition: 0.6s ease;
}

.hero-img:hover img {
  transform: scale(1.07);
}

/* ============================= */
/*          RESPONSIVE           */
/* ============================= */
@media (max-width: 900px) {
  .modern-hero {
    flex-direction: column;
    text-align: center;
    padding: 60px 6%;
  }

  .left, .right {
    width: 100%;
  }

  .title {
    font-size: 2.4rem;
  }

  .hero-img {
    height: 360px;
  }
}
</style>
