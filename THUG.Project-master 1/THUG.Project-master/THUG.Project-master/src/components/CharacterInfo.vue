<template>
  <div class="character-info">
    <div v-if="!showModal" class="character-button" @click="showCharacters">
      <span class="emoji">👥</span>
      <h3>Charaktere</h3>
      <p>Lerne die wichtigsten Figuren kennen</p>
    </div>

    <div v-else class="modal" @click.self="closeModal">
      <div class="modal-content">
        <button class="close-button" @click="closeModal">×</button>
        <h2>Die Charaktere</h2>
        <p class="description">Lerne die wichtigsten Figuren der Geschichte kennen</p>

        <div class="characters-grid">
          <div v-for="character in characters" :key="character.name" class="character-card">
            <div class="character-image-placeholder">
              <span>{{ character.name }}</span>
            </div>
            <h3>{{ character.name }}</h3>
            <p class="character-role">{{ character.role }}</p>
            <p class="character-description">{{ character.description }}</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'CharacterInfo',
  data() {
    return {
      showModal: false,
      characters: [
        {
          name: "Starr Carter",
          role: "Hauptfigur",
          age: "16 Jahre",
          location: "Garden Heights & Williamson Prep",
          description: "Eine 16-jährige Schülerin, die zwischen zwei Welten lebt: ihrem armen, überwiegend schwarzen Wohnviertel Garden Heights und ihrer reichen, überwiegend weißen Privatschule Williamson Prep. Sie ist intelligent, mutig und steht vor der Herausforderung, ihre Identität in beiden Welten zu finden.",
          image: null // Platzhalter für späteres Bild
        },
        {
          name: "Khalil Harris",
          role: "Starrs bester Freund",
          age: "16 Jahre",
          location: "Garden Heights",
          description: "Starrs bester Freund aus der Kindheit. Er ist ein junger Mann, der sich um seine Familie kümmert und versucht, im schwierigen Umfeld von Garden Heights seinen Weg zu finden. Seine Geschichte wird zum Auslöser für wichtige Ereignisse im Buch.",
          image: null
        },
        {
          name: "Maverick Carter",
          role: "Starrs Vater",
          age: "40 Jahre",
          location: "Garden Heights",
          description: "Ein ehemaliger Gang-Mitglied, der sich für seine Familie und Community einsetzt. Er betreibt einen Lebensmittelladen und lehrt seine Kinder wichtige Lektionen über Rassismus und soziale Gerechtigkeit. Er ist ein starker, aber auch fürsorglicher Vater.",
          image: null
        },
        {
          name: "Lisa Carter",
          role: "Starrs Mutter",
          age: "38 Jahre",
          location: "Garden Heights",
          description: "Eine starke, liebevolle Mutter, die als Krankenschwester arbeitet. Sie unterstützt ihre Familie und versucht, ihre Kinder vor den Gefahren der Straße zu schützen, während sie gleichzeitig ihre Unabhängigkeit fördert.",
          image: null
        },
        {
          name: "Seven Carter",
          role: "Starrs Halbbruder",
          age: "18 Jahre",
          location: "Garden Heights",
          description: "Starrs älterer Halbbruder, der bei seinem Vater lebt. Er ist ein verantwortungsbewusster junger Mann, der sich um seine jüngeren Geschwister kümmert und versucht, ein gutes Vorbild zu sein.",
          image: null
        },
        {
          name: "Chris",
          role: "Starrs Freund",
          age: "16 Jahre",
          location: "Williamson Prep",
          description: "Starrs weißer Freund von der Privatschule. Er ist offen, verständnisvoll und versucht, Starrs Situation zu verstehen. Ihre Beziehung zeigt die Herausforderungen interkultureller Beziehungen.",
          image: null
        }
      ]
    }
  },
  methods: {
    showCharacters() {
      this.showModal = true;
    },
    closeModal() {
      this.showModal = false;
    }
  }
}
</script>

<style scoped>
.character-info {
  width: 100%;
  height: 100%;
}

.character-button {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: white;
  border: none;
  border-radius: 20px;
  padding: 2rem;
  box-shadow: 0 4px 16px rgba(0,0,0,0.1);
  transition: all 0.3s ease;
  cursor: pointer;
  gap: 1rem;
}

.character-button:hover {
  transform: translateY(-5px);
  box-shadow: 0 6px 20px rgba(0,0,0,0.15);
}

.emoji {
  font-size: 3rem;
}

.modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0,0,0,0.8);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal-content {
  background: white;
  padding: 2rem;
  border-radius: 20px;
  max-width: 1000px;
  width: 90%;
  max-height: 90vh;
  overflow-y: auto;
  position: relative;
}

.close-button {
  position: absolute;
  top: 1rem;
  right: 1rem;
  background: none;
  border: none;
  font-size: 2rem;
  cursor: pointer;
  color: var(--dark-color);
  transition: transform 0.3s ease;
}

.close-button:hover {
  transform: rotate(90deg);
}

.modal h2 {
  color: var(--primary-color);
  margin-bottom: 2rem;
  text-align: center;
  font-size: 2rem;
}

.modal p {
  color: var(--text-color);
  margin-bottom: 2rem;
  line-height: 1.6;
}

.characters-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
  margin-top: 2rem;
}

.character-card {
  background: var(--light-color);
  border-radius: 15px;
  padding: 1.5rem;
  box-shadow: 0 4px 15px rgba(0,0,0,0.1);
  transition: transform 0.3s ease;
  position: relative;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.character-image-placeholder {
  width: 150px;
  height: 250px;
  background: var(--primary-color);
  border-radius: 10px;
  display: flex;
  justify-content: center;
  align-items: center;
  color: white;
  font-size: 1.5rem;
  font-weight: bold;
  margin: 0 auto 1rem;
  box-shadow: 0 4px 16px rgba(0,0,0,0.2);
  writing-mode: vertical-rl;
  text-orientation: mixed;
  transform: rotate(180deg);
}

.character-card:hover {
  transform: translateY(-5px);
}

.character-card h3 {
  color: var(--primary-color);
  font-size: 1.5rem;
  margin-bottom: 0.5rem;
  font-weight: bold;
}

.character-role {
  color: var(--secondary-color);
  font-size: 1.1rem;
  margin-bottom: 1rem;
  font-weight: 500;
}

.character-description {
  font-size: 1rem;
  line-height: 1.6;
  color: var(--text-color);
}

@media (max-width: 768px) {
  .modal-content {
    width: 95%;
    padding: 1.5rem;
  }
  
  .characters-grid {
    grid-template-columns: 1fr;
  }
  
  .emoji {
    font-size: 2.5rem;
  }
  
  .modal h2 {
    font-size: 1.5rem;
  }
}
</style> 