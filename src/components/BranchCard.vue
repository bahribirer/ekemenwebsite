<template>
  <div class="branch-card">
    <div class="icon-wrap">
      <i class="pi pi-map-marker"></i>
    </div>
    <span class="district">{{ name }}</span>
  </div>
</template>

<script setup>
defineProps({
  name: String
})
</script>

<style scoped>
/* =================================== */
/*     PREMIUM BRANCH CARD DESIGN      */
/* =================================== */

.branch-card {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 20px 24px;

  background: #ffffff;
  border-radius: 14px;
  border: 1px solid rgba(0,0,0,0.05);

  cursor: default;
  transition: 0.28s ease;

  /* Premium shadow */
  box-shadow: 0px 4px 16px rgba(0,0,0,0.04);
}

/* Marker Icon Wrapper */
.icon-wrap {
  width: 42px;
  height: 42px;
  border-radius: 12px;

  display: flex;
  align-items: center;
  justify-content: center;

  background: rgba(197,164,109,0.12); /* soft gold */
  border: 1px solid rgba(197,164,109,0.25);
  transition: 0.28s ease;
}

.icon-wrap i {
  font-size: 1.35rem;
  color: #c5a46d; /* premium gold */
}

/* Text */
.district {
  font-size: 1.15rem;
  font-weight: 600;
  color: #1d1d1d;
  letter-spacing: 0.2px;
}

/* Hover Effects */
.branch-card:hover {
  transform: translateY(-4px);
  box-shadow: 0px 10px 28px rgba(0,0,0,0.10);
  border-color: rgba(197,164,109,0.35);
}

.branch-card:hover .icon-wrap {
  background: rgba(197,164,109,0.18);
  border-color: rgba(197,164,109,0.45);
}
</style>
