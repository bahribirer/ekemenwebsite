<template>
  <div class="home-page">

    <!-- Üst iletişim barı -->

    <!-- Navbar -->
    <Navbar />

    <!-- Hero -->
    <HeroSection />

    <!-- Şubeler -->
   <section id="subeler" class="branches-section">
  <h2 class="section-title">İstanbul Şubeleri</h2>

  <div class="branches-wrapper">

    <BranchCard name="Gaziosmanpaşa" />
    <BranchCard name="Beylikdüzü" />
    <BranchCard name="Başakşehir" />
    <BranchCard name="Bağcılar" />
    <BranchCard name="Şişli" />
    <BranchCard name="Esenyurt" />
    <BranchCard name="Maltepe" />
    <BranchCard name="Küçükçekmece" />
    <BranchCard name="Avcılar" />
    <BranchCard name="Arnavutköy" />
    <BranchCard name="Bakırköy" />
    <BranchCard name="Bayrampaşa" />
    <BranchCard name="Eyüpsultan" />
    <BranchCard name="Ümraniye" />
    <BranchCard name="Bahçelievler" />
    <BranchCard name="Kartal" />
    <BranchCard name="Kocaeli ( Kartepe )" />
    <BranchCard name="Yalova ( Çınarcık )" />


  </div>
</section>

    <section id="iletisim">
  <ContactBar />
</section>



    <!-- Footer -->
    <Footer />

  </div>
</template>

<script setup>
import ContactBar from '../components/ContactBar.vue'
import Navbar from '../components/Navbar.vue'
import HeroSection from '../components/HeroSection.vue'
import BranchCard from '../components/BranchCard.vue'
import Footer from '../components/Footer.vue'
</script>

<style scoped>
.branches-section {
  padding: 80px 8%;
  background: #fafafa;
  border-top: 1px solid #eee;

  .section-title {
    font-size: 2rem;
    font-weight: 800;
    color: #222;
    text-align: center;
    margin-bottom: 40px;
  }

  .branches-wrapper {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
  margin-top: 30px;
  }
}

</style>
