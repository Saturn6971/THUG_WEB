<template>
  <div class="character-card" @click="showDetails">
    <div class="character-image">
      <img :src="character.image" :alt="character.name">
    </div>
    <div class="character-info">
      <h3>{{ character.name }}</h3>
      <p class="character-role">{{ character.role }}</p>
    </div>
    <div class="character-modal" v-if="isVisible">
      <div class="modal-content">
        <button class="close-button" @click="closeModal">&times;</button>
        <h2>{{ character.name }}</h2>
        <div class="character-details">
          <img :src="character.image" :alt="character.name" class="modal-image">
          <div class="character-description">
            <p>{{ character.description }}</p>
            <div class="character-quote" v-if="character.quote">
              "{{ character.quote }}"
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'CharacterCard',
  props: {
    character: {
      type: Object,
      required: true
    }
  },
  data() {
    return {
      isVisible: false
    }
  },
  methods: {
    showDetails() {
      this.isVisible = true
    },
    closeModal() {
      this.isVisible = false
    }
  }
}
</script>

<style scoped>
.character-card {
  background: white;
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  cursor: pointer;
  transition: transform 0.3s;
}

.character-card:hover {
  transform: translateY(-5px);
}

.character-image {
  width: 100%;
  height: 200px;
  overflow: hidden;
}

.character-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.character-info {
  padding: 1rem;
}

.character-role {
  color: var(--primary-color);
  font-size: 0.9rem;
  margin-top: 0.5rem;
}

.character-modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.8);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal-content {
  background: white;
  padding: 2rem;
  border-radius: 10px;
  max-width: 800px;
  width: 90%;
  position: relative;
}

.close-button {
  position: absolute;
  top: 1rem;
  right: 1rem;
  background: none;
  border: none;
  font-size: 1.5rem;
  cursor: pointer;
  color: var(--dark-color);
}

.character-details {
  display: grid;
  grid-template-columns: 1fr 2fr;
  gap: 2rem;
  margin-top: 2rem;
}

.modal-image {
  width: 100%;
  height: 300px;
  object-fit: cover;
  border-radius: 10px;
}

.character-description {
  line-height: 1.8;
}

.character-quote {
  margin-top: 2rem;
  font-style: italic;
  color: var(--primary-color);
  padding: 1rem;
  background: var(--light-color);
  border-radius: 5px;
}

@media (max-width: 768px) {
  .character-details {
    grid-template-columns: 1fr;
  }
  
  .modal-image {
    height: 200px;
  }
}
</style> 