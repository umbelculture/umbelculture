<template>
  <div class="gallery">
    <div class="container">
      <header class="page-header">
        <h2>Curated Collection</h2>
        <p>Explore our complete catalog</p>
      </header>
      
      <div class="product-grid">
        <div v-for="product in products" :key="product.id" class="product-card">
          <div class="product-image">
            <img :src="product.url" :alt="product.name" />
          </div>
          <div class="product-info">
            <h3>{{ product.name }}</h3>
            <p class="price">{{ product.price }}</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue';

// Dynamically import all PNG images from the products directory
const images = import.meta.glob('../assets/products/*.png', { eager: true, import: 'default' });

const products = computed(() => {
  return Object.keys(images).map((path, index) => {
    // Extract a cleaner name from the filename or just use a generic one
    const fileName = path.split('/').pop();
    return {
      id: index + 1,
      name: (index + 1).toString().padStart(3, '0'),
      price: '$80-$95',
      url: images[path]
    };
  });
});
</script>

<style scoped>
.gallery {
  padding: 4rem 0;
}

.container {
  max-width: 1400px; /* Increased width for more items */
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
  margin-bottom: 0.5rem;
}

.page-header p {
  color: #666;
  font-size: 1.1rem;
}

.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 2rem;
}

.product-card {
  transition: transform 0.3s ease;
}

.product-card:hover {
  transform: translateY(-5px);
}

.product-image {
  aspect-ratio: 1 / 1; /* Square aspect ratio */
  background-color: #f5f5f5;
  margin-bottom: 1.25rem;
  overflow: hidden;
}

.product-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.product-info h3 {
  font-family: 'Playfair Display', serif;
  font-size: 1.1rem;
  margin-bottom: 0.4rem;
}

.price {
  color: #c5a059;
  font-weight: 600;
  font-size: 0.95rem;
}
</style>
