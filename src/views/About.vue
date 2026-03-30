<template>
  <div class="about">
    <div class="container">
      <header class="page-header">
        <h2>Our Story</h2>
      </header>
      
      <div class="content">
        <div class="image-wrapper">
          <img src="../assets/marketPhoto.jpeg" alt="Our shop at the market" />
        </div>
        <div class="text-content">
          <p>Founded with a passion for the timeless beauty of traditional craftsmanship, Umbel Culture is dedicated to bringing old-style umbrellas into modern daily life.</p>
          <p>Handcrafted in Sichuan, China, each carefully curated piece carries over four centuries of craftsmanship passed down through generations. Whether sheltering you in the rain, or brightening your home as a piece of art, those exquisite rain gears embody both function and artistry, adding a touch of elegance and a quiet sense of refinement to everyday living.</p>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.about {
  padding: 4rem 0;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem;
}

.page-header {
  text-align: center;
  margin-bottom: 4rem;
}

.page-header h2 {
  font-family: 'Playfair Display', serif;
  font-size: 2.5rem;
}

.content {
  display: grid;
  grid-template-columns: 1fr 1.2fr;
  gap: 5rem;
  align-items: center;
}

.image-wrapper {
  background-color: #f5f5f5;
  aspect-ratio: 4/5;
  overflow: hidden;
}

.image-wrapper img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.text-content h3 {
  font-family: 'Playfair Display', serif;
  font-size: 2rem;
  margin-bottom: 2rem;
  color: #c5a059;
}

.text-content p {
  font-size: 1.1rem;
  line-height: 1.8;
  color: #555;
  margin-bottom: 1.5rem;
}

@media (max-width: 992px) {
  .content {
    grid-template-columns: 1fr;
    gap: 3rem;
  }
}
</style>
