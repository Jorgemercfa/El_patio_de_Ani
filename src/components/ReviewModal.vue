<script setup>
import { ref, watch } from 'vue';
import { addGlobalReview } from '@/auth/reviewServicesRepo';
import { useSession } from '@/auth/session';

const props = defineProps({ open: { type: Boolean, default: false } });
const emit = defineEmits(['close', 'saved']);
const { isAuthenticated, state } = useSession();

const emptyForm = () => ({ stars: 5, text: '', name: '', lastName: '' });
const form = ref(emptyForm()); // se conserva si se cierra sin enviar
const dialog = ref(null);
const submitting = ref(false);
const errorMessage = ref('');

watch(() => props.open, (open) => {
  if (open) dialog.value.showModal();
  else dialog.value.close();
});

function requestClose() {
  if (!submitting.value) emit('close');
}

async function handleSubmit() {
  if (submitting.value) return;
  const guestName = `${form.value.name.trim()} ${form.value.lastName.trim()}`.trim();

  if (!isAuthenticated.value && !form.value.name.trim()) {
    errorMessage.value = 'Escribe tu nombre.';
    return;
  }
  if (!form.value.text.trim()) {
    errorMessage.value = 'Escribe un comentario antes de enviar.';
    return;
  }

  submitting.value = true;
  errorMessage.value = '';
  try {
    await addGlobalReview({
      stars: form.value.stars,
      text: form.value.text.trim(),
      author: isAuthenticated.value ? (state.user?.name || 'Cliente verificado') : guestName,
    });
    form.value = emptyForm();
    emit('saved');
  } catch (err) {
    errorMessage.value = 'No se pudo enviar la reseña. Intenta de nuevo.';
    console.error('[Reviews] Error enviando reseña:', err);
  } finally {
    submitting.value = false;
  }
}
</script>

<template>
  <dialog
    ref="dialog"
    class="modal"
    aria-labelledby="modal-title"
    @cancel.prevent="requestClose"
    @close="emit('close')"
    @click.self="requestClose"
  >
    <form class="modal-body" novalidate @submit.prevent="handleSubmit">
      <div class="modal-header">
        <h2 id="modal-title">Deja tu reseña</h2>
        <button type="button" class="close-btn" aria-label="Cerrar" @click="requestClose">✕</button>
      </div>

      <fieldset class="stars">
        <legend>Tu calificación</legend>
        <button
          v-for="n in 5"
          :key="n"
          type="button"
          class="star-btn"
          :class="{ active: n <= form.stars }"
          :aria-label="`${n} de 5 estrellas`"
          :aria-pressed="n === form.stars"
          @click="form.stars = n"
        >★</button>
      </fieldset>

      <p v-if="isAuthenticated" class="session-hint">
        Firmando como <strong>{{ state.user?.name }}</strong>
      </p>
      <template v-else>
        <label>Tu nombre
          <input v-model="form.name" type="text" placeholder="Ej: María" autocomplete="given-name" />
        </label>
        <label>Tu apellido (opcional)
          <input v-model="form.lastName" type="text" placeholder="Ej: García" autocomplete="family-name" />
        </label>
      </template>

      <label>Tu comentario
        <textarea v-model="form.text" rows="4" maxlength="600" placeholder="Cuéntanos cómo fue tu experiencia..."></textarea>
        <span class="char-count">{{ form.text.length }}/600</span>
      </label>

      <p v-if="errorMessage" class="error" role="alert">{{ errorMessage }}</p>

      <button type="submit" class="btn-submit" :disabled="submitting">
        {{ submitting ? 'Enviando...' : 'Enviar reseña' }}
      </button>
    </form>
  </dialog>
</template>

<style scoped>
.modal {
  width: min(520px, calc(100% - 32px));
  max-height: 90dvh;
  padding: 0;
  border: none;
  border-radius: 24px;
  font-family: 'Nunito', sans-serif;
  box-shadow: 0 24px 60px rgba(45, 62, 148, 0.3);
}
.modal::backdrop { background: rgba(20, 25, 60, 0.55); }
:global(body:has(dialog[open])) { overflow: hidden; }

.modal-body { display: flex; flex-direction: column; gap: 16px; padding: 28px; }
.modal-header { display: flex; justify-content: space-between; align-items: center; }
.modal-header h2 { margin: 0; color: #2D3E94; font-size: 1.5rem; }
.close-btn { background: none; border: none; font-size: 1.3rem; cursor: pointer; padding: 8px; }

.stars { border: none; padding: 0; margin: 0; }
.star-btn { background: none; border: none; padding: 0 4px 0 0; font-size: 2.2rem; color: #ddd; cursor: pointer; }
.star-btn.active { color: #FFD200; }

label, legend { font-weight: 600; font-size: 0.9rem; color: #333; }
label { display: flex; flex-direction: column; gap: 6px; }
input, textarea {
  padding: 12px 14px;
  border: 1.5px solid #ddd;
  border-radius: 12px;
  font: 400 1rem 'Nunito', sans-serif;
}
input:focus, textarea:focus { outline: none; border-color: #E91E81; }
.char-count { font-weight: 400; font-size: 0.78rem; color: #888; text-align: right; }

.session-hint { margin: 0; padding: 10px 14px; border-radius: 10px; background: #e9f9ef; color: #146c36; }
.error { margin: 0; color: #b00020; font-weight: 700; }

.btn-submit {
  padding: 14px;
  border: none;
  border-radius: 999px;
  background: linear-gradient(135deg, #E91E81, #C2185B);
  color: white;
  font: 700 1rem 'Nunito', sans-serif;
  cursor: pointer;
}
.btn-submit:disabled { opacity: 0.6; cursor: not-allowed; }

/* Móvil: el pop-up sube desde abajo */
@media (max-width: 600px) {
  .modal { width: 100%; max-width: 100%; margin: auto 0 0; border-radius: 24px 24px 0 0; }
  .modal-body { padding: 20px 16px; }
}
</style>