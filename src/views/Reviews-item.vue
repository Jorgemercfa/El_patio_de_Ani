<script setup>
import { ref, onMounted } from 'vue';
import Navbar from '@/components/Navbar-item.vue';
import Footer from '@/components/Footer-item.vue';
import ReviewModal from '@/components/ReviewModal.vue';
import { fetchGlobalReviews } from '@/auth/reviewServicesRepo';

const reviews = ref([]);
const loading = ref(true);
const loadError = ref(false);
const modalOpen = ref(false);
const successMessage = ref('');

async function loadReviews() {
  loadError.value = false;
  try {
    reviews.value = await fetchGlobalReviews(true);
  } catch (err) {
    loadError.value = true;
    console.error('[Reviews] Error cargando reseñas:', err);
  } finally {
    loading.value = false;
  }
}

async function handleSaved() {
  modalOpen.value = false;
  successMessage.value = '✅ ¡Gracias por tu reseña!';
  setTimeout(() => { successMessage.value = ''; }, 4000);
  await loadReviews();
}

onMounted(loadReviews);
</script>

<template>
  <header>
    <Navbar />
  </header>

  <div class="reviews-wrapper">
    <h1 class="title-reviews">Reseñas</h1>

    <!-- Botón para dejar reseña, encima de la lista -->
    <div class="actions">
      <button type="button" class="btn-write" @click="modalOpen = true">
        ✍️ Escribir reseña
      </button>
      <p class="success" role="status">{{ successMessage }}</p>
    </div>

    <section class="reviews-section">
      <h2 class="section-heading">Lo que dicen nuestros clientes ⭐</h2>
      <p class="reviews-subtitle">Familias que confiaron en nosotros</p>

      <div v-if="loading" class="empty-state">Cargando reseñas...</div>

      <div v-else-if="loadError" class="empty-state">
        No se pudieron cargar las reseñas.
        <button type="button" class="btn-retry" @click="loadReviews">Reintentar</button>
      </div>

      <div v-else-if="reviews.length > 0" class="reviews-grid">
        <article v-for="review in reviews" :key="review._docId" class="review-card">
          <div class="review-stars" :aria-label="`${review.stars} de 5 estrellas`">
            <span v-for="n in review.stars" :key="n">⭐</span>
          </div>
          <p class="review-text">"{{ review.text }}"</p>
          <div class="review-author">
            <div class="review-avatar">{{ review.author.charAt(0).toUpperCase() }}</div>
            <span class="review-name">{{ review.author }}</span>
          </div>
        </article>
      </div>

      <div v-else class="empty-state">
        Aún no hay reseñas. ¡Sé el primero en compartir tu experiencia!
      </div>
    </section>
  </div>

  <ReviewModal :open="modalOpen" @close="modalOpen = false" @saved="handleSaved" />

  <footer>
    <Footer />
  </footer>
</template>

<style scoped>
.reviews-wrapper {
  max-width: 1100px;
  margin: 0 auto;
  padding: 100px 20px 60px;
  font-family: 'Nunito', sans-serif;
}

.title-reviews, .section-heading {
  font-weight: 800;
  background: linear-gradient(135deg, #E91E81, #2D3E94);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
.title-reviews { font-size: clamp(1.8rem, 2vw + 1rem, 2.5rem); margin-bottom: 40px; position: relative; }
.title-reviews::after {
  content: '';
  position: absolute;
  left: 0;
  bottom: -10px;
  width: 64px;
  height: 4px;
  border-radius: 5px;
  background: #E91E81;
}
.section-heading { font-size: 1.6rem; margin: 0 0 8px; }

.actions { display: flex; flex-wrap: wrap; align-items: center; gap: 16px; margin-bottom: 24px; }
.btn-write {
  padding: 14px 32px;
  border: none;
  border-radius: 999px;
  background: linear-gradient(135deg, #E91E81, #C2185B);
  color: white;
  font: 700 1rem 'Nunito', sans-serif;
  cursor: pointer;
  box-shadow: 0 4px 16px rgba(233, 30, 129, 0.35);
}
.success { margin: 0; color: #146c36; font-weight: 700; }

.reviews-section {
  background: linear-gradient(135deg, #fff0f7 0%, #f0f4ff 100%);
  border-radius: 32px;
  padding: 48px;
}
.reviews-subtitle { font-size: 0.95rem; color: #777; margin: 8px 0 32px; }
.reviews-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px; }

.review-card {
  background: white;
  border-radius: 20px;
  padding: 24px;
  border: 1px solid rgba(233, 30, 129, 0.12);
  box-shadow: 0 4px 16px rgba(233, 30, 129, 0.08);
}
.review-stars { margin-bottom: 12px; }
.review-text {
  color: #2D3E94;
  font-size: 0.92rem;
  font-style: italic;
  line-height: 1.65;
  margin: 0 0 18px;
  overflow-wrap: anywhere;
}
.review-author { display: flex; align-items: center; gap: 10px; }
.review-avatar {
  width: 36px;
  height: 36px;
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  background: linear-gradient(135deg, #E91E81, #2D3E94);
  color: white;
  font-weight: 700;
}
.review-name { font-size: 0.85rem; font-weight: 600; color: #777; }

.empty-state { text-align: center; color: #777; padding: 40px; }
.btn-retry { margin-left: 8px; cursor: pointer; }

@media (max-width: 900px) {
  .reviews-grid { grid-template-columns: repeat(2, 1fr); }
  .reviews-section { padding: 32px 24px; }
}
@media (max-width: 600px) {
  .reviews-grid { grid-template-columns: 1fr; }
  .reviews-section { padding: 24px 16px; }
  .btn-write { width: 100%; }
}
</style>