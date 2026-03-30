<template>
  <footer class="footer">
    <div class="container">
      <div class="footer-content">
        <div class="footer-section">
          <h3>Umbel Culture</h3>
          <p>Exquisite quality, timeless elegance.</p>
        </div>
        <div class="footer-section">
          <h4>FOLLOW US</h4>
          <div class="social-links">
            <a href="https://www.instagram.com/umbel633/">Instagram</a>
          </div>
        </div>
      </div>
      <div class="footer-bottom">
        <p>&copy; 2026 Umbel Culture. All rights reserved.</p>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  background-color: #333;
  color: #fff;
  padding: 4rem 0 2rem;
  margin-top: 4rem;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem;
}

.footer-content {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 3rem;
  margin-bottom: 3rem;
}

.footer-section h3, .footer-section h4 {
  font-family: 'Playfair Display', serif;
  margin-bottom: 1.5rem;
  letter-spacing: 1px;
}

.footer-section p {
  color: #ccc;
  font-size: 0.9rem;
  line-height: 1.6;
}

.social-links {
  display: flex;
  gap: 1rem;
}

.social-links a {
  color: #ccc;
  text-decoration: none;
  font-size: 0.9rem;
  transition: color 0.3s ease;
}

.social-links a:hover {
  color: #c5a059;
}

.footer-bottom {
  border-top: 1px solid #444;
  padding-top: 2rem;
  text-align: center;
}

.footer-bottom p {
  color: #888;
  font-size: 0.8rem;
}
</style>
