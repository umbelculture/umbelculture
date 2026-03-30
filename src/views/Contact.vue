<template>
  <div class="contact">
    <div class="container">
      <header class="page-header">
        <h2>Get In Touch</h2>
        <p>We'd love to hear from you</p>
        <div class="email-container">
          <a href="mailto:umbelculture@gmail.com" class="email-link">umbelculture@gmail.com</a>
        </div>
      </header>
    </div>
  </div>
</template>

<style scoped>
.contact {
  padding: 8rem 0;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem;
}

.page-header h2 {
  font-family: 'Playfair Display', serif;
  font-size: 3rem;
  margin-bottom: 1rem;
}

.page-header p {
  color: #666;
  font-size: 1.2rem;
  margin-bottom: 3rem;
}

.email-container {
  margin-top: 2rem;
}

.email-link {
  font-size: 1.5rem;
  color: #c5a059;
  text-decoration: none;
  font-weight: 500;
  border-bottom: 2px solid transparent;
  transition: all 0.3s ease;
}

.email-link:hover {
  border-bottom-color: #c5a059;
  opacity: 0.8;
}
</style>
