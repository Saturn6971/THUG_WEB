<template>
  <div class="character-puzzle">
    <div v-if="!externalTrigger && !showModal" class="puzzle-button" @click="showInstructions">
      <span class="emoji">🧩</span>
      <h3>Charakter-Puzzle</h3>
    </div>

    <div v-if="showModal" class="modal" @click.self="closeModal">
      <div class="modal-content">
        <button class="close-button" @click="closeModal">×</button>
        <div class="game-header">
          <h2>Charakter-Puzzle</h2>
          <p>Verbinde die Charaktere mit ihren Eigenschaften</p>
          <div class="game-stats">
            <span>Gefunden: {{ foundMatches }}/{{ totalMatches }}</span>
          </div>
        </div>

        <div class="puzzle-container">
          <div class="characters-side">
            <div
              v-for="(character, index) in characters"
              :key="'char-' + index"
              class="character-card"
              :class="{ 
                'selected': selectedCharacter === index,
                'matched': character.isMatched,
                'shake': shakeCharacter === index
              }"
              @click="selectCharacter(index)"
              :style="character.isMatched && character.color ? 'background: linear-gradient(90deg, ' + character.color + ', #fff); border-left: 8px solid ' + character.color + '; box-shadow: 0 0 12px ' + character.color + '55;' : ''"
            >
              <div class="character-content">
                <span class="character-icon">{{ character.icon }}</span>
                <h4>{{ character.name }}</h4>
                <span v-if="character.isMatched" class="match-icon">🔗</span>
              </div>
            </div>
          </div>

          <div class="traits-side">
            <div
              v-for="(trait, index) in traits"
              :key="'trait-' + index"
              class="trait-card"
              :class="{ 
                'selected': selectedTrait === index,
                'matched': trait.isMatched,
                'shake': shakeTrait === index
              }"
              @click="selectTrait(index)"
              :style="trait.isMatched && trait.color ? 'background: linear-gradient(90deg, #fff, ' + trait.color + '); border-right: 8px solid ' + trait.color + '; box-shadow: 0 0 12px ' + trait.color + '55;' : ''"
            >
              <div class="trait-content">
                <p>{{ trait.description }}</p>
                <span v-if="trait.isMatched" class="match-icon">🔗</span>
              </div>
            </div>
          </div>
        </div>

        <div v-if="isGameOver" class="game-over-message">
          <h3>Glückwunsch! 🎉</h3>
          <p>Du hast alle Charaktere kennengelernt!</p>
          <p class="book-hint">Lies "The Hate U Give", um ihre Geschichten zu entdecken!</p>
          <button @click="resetGame" class="restart-button">Neu starten</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'CharacterPuzzle',
  data() {
    return {
      showModal: false,
      selectedCharacter: null,
      selectedTrait: null,
      foundMatches: 0,
      totalMatches: 6,
      isGameOver: false,
      colors: [
        '#FF6B6B', // Rot
        '#4ECDC4', // Türkis
        '#45B7D1', // Blau
        '#96CEB4', // Grün
        '#FFEEAD', // Gelb
        '#D4A5A5'  // Rosa
      ],
      characters: [
        {
          name: 'Starr',
          icon: '👧',
          isMatched: false,
          correctTrait: 0,
          color: null
        },
        {
          name: 'Khalil',
          icon: '👦',
          isMatched: false,
          correctTrait: 1,
          color: null
        },
        {
          name: 'Maverick',
          icon: '👨',
          isMatched: false,
          correctTrait: 2,
          color: null
        },
        {
          name: 'Lisa',
          icon: '👩',
          isMatched: false,
          correctTrait: 3,
          color: null
        },
        {
          name: 'Seven',
          icon: '🧑',
          isMatched: false,
          correctTrait: 4,
          color: null
        },
        {
          name: 'Hailey',
          icon: '👱‍♀️',
          isMatched: false,
          correctTrait: 5,
          color: null
        }
      ],
      traits: [
        {
          description: 'Zwei Welten: Garden Heights & Privatschule',
          isMatched: false,
          color: null
        },
        {
          description: 'Bester Freund von Starr, schwere Entscheidung',
          isMatched: false,
          color: null
        },
        {
          description: 'Ex-Gangmitglied, jetzt Ladenbesitzer',
          isMatched: false,
          color: null
        },
        {
          description: 'Krankenschwester, beschützt Familie',
          isMatched: false,
          color: null
        },
        {
          description: 'Halbbruder, zwischen zwei Familien',
          isMatched: false,
          color: null
        },
        {
          description: 'Schulfreundin, versteht Starrs Welt nicht',
          isMatched: false,
          color: null
        }
      ],
      matchColors: Array(6).fill(null), // Für jedes Paar die Match-Farbe
      shakeCharacter: null,
      shakeTrait: null
    }
  },
  props: {
    externalTrigger: {
      type: Boolean,
      default: false
    }
  },
  methods: {
    showInstructions() {
      this.showModal = true
      this.initializeGame()
    },
    
    closeModal() {
      this.showModal = false
      this.isGameOver = false
    },
    
    initializeGame() {
      // Charaktere und Eigenschaften jeweils unabhängig mischen
      const shuffledCharacters = [...this.characters].sort(() => Math.random() - 0.5)
      const shuffledTraits = [...this.traits].sort(() => Math.random() - 0.5)

      // Mapping: Für jeden Charakter die description der passenden Eigenschaft merken
      const charToTraitDesc = {
        'Starr': 'Zwei Welten: Garden Heights & Privatschule',
        'Khalil': 'Bester Freund von Starr, schwere Entscheidung',
        'Maverick': 'Ex-Gangmitglied, jetzt Ladenbesitzer',
        'Lisa': 'Krankenschwester, beschützt Familie',
        'Seven': 'Halbbruder, zwischen zwei Familien',
        'Hailey': 'Schulfreundin, versteht Starrs Welt nicht'
      }

      // Weise jedem Charakter die Position der passenden Eigenschaft im geshuffelten traits-Array zu
      shuffledCharacters.forEach((char) => {
        const desc = charToTraitDesc[char.name]
        const idx = shuffledTraits.findIndex(tr => tr.description === desc)
        char.correctTrait = idx
        char.isMatched = false
        char.color = null
      })
      shuffledTraits.forEach(trait => {
        trait.isMatched = false
        trait.color = null
      })

      this.characters = shuffledCharacters
      this.traits = shuffledTraits
      this.matchColors = this.colors.slice(0, this.characters.length).sort(() => Math.random() - 0.5)
      this.selectedCharacter = null
      this.selectedTrait = null
      this.foundMatches = 0
      this.isGameOver = false
      this.shakeCharacter = null
      this.shakeTrait = null
    },
    
    selectCharacter(index) {
      if (this.characters[index].isMatched) return
      
      if (this.selectedCharacter === index) {
        this.selectedCharacter = null
      } else {
        this.selectedCharacter = index
        this.checkMatch()
      }
    },
    
    selectTrait(index) {
      if (this.traits[index].isMatched) return
      
      if (this.selectedTrait === index) {
        this.selectedTrait = null
      } else {
        this.selectedTrait = index
        this.checkMatch()
      }
    },
    
    checkMatch() {
      if (this.selectedCharacter === null || this.selectedTrait === null) return
      const character = this.characters[this.selectedCharacter]
      const trait = this.traits[this.selectedTrait]
      if (character.correctTrait === this.selectedTrait) {
        character.isMatched = true
        trait.isMatched = true
        // Gleiche, zufällige Farbe für dieses Paar
        const matchColor = this.matchColors[this.foundMatches]
        character.color = matchColor
        trait.color = matchColor
        this.foundMatches++
        if (this.foundMatches === this.totalMatches) {
          this.isGameOver = true
        }
        this.selectedCharacter = null
        this.selectedTrait = null
      } else {
        // Falsche Kombination - nur die aktuelle Auswahl wird rot und geschüttelt
        this.shakeCharacter = this.selectedCharacter
        this.shakeTrait = this.selectedTrait
        const originalCharColor = character.color
        const originalTraitColor = trait.color
        character.color = '#FF0000'
        trait.color = '#FF0000'
        const wrongChar = this.selectedCharacter
        const wrongTrait = this.selectedTrait
        setTimeout(() => {
          character.color = originalCharColor
          trait.color = originalTraitColor
          // Nur zurücksetzen, wenn die Auswahl noch die gleiche ist
          if (this.shakeCharacter === wrongChar) this.shakeCharacter = null
          if (this.shakeTrait === wrongTrait) this.shakeTrait = null
          this.selectedCharacter = null
          this.selectedTrait = null
        }, 400)
      }
    },
    
    resetGame() {
      this.initializeGame()
    }
  }
}
</script>

<style scoped>
.character-puzzle {
  width: 100%;
  height: 100%;
}

.puzzle-button {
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

.puzzle-button:hover {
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
  padding: 1.2rem 1.5rem;
  border-radius: 14px;
  width: 92%;
  max-width: 900px;
  height: 75vh;
  min-height: 420px;
  display: flex;
  flex-direction: column;
  position: relative;
}

.close-button {
  position: absolute;
  top: 0.5rem;
  right: 0.5rem;
  background: none;
  border: none;
  font-size: 1.5rem;
  cursor: pointer;
  color: var(--dark-color);
  transition: transform 0.3s ease;
  z-index: 2;
}

.close-button:hover {
  transform: rotate(90deg);
}

.game-header {
  text-align: center;
  padding: 0.5rem;
  margin-bottom: 1rem;
}

h2 {
  margin: 0 0 0.5rem 0;
  font-size: 1.2rem;
}

p {
  margin: 0 0 0.5rem 0;
  font-size: 0.9rem;
}

.game-stats {
  display: flex;
  justify-content: center;
  gap: 1rem;
  margin: 0.5rem 0;
  font-size: 0.9rem;
}

.puzzle-container {
  display: flex;
  gap: 2vw;
  flex: 1;
  min-height: 0;
  padding: 0.2rem 2vw;
  align-items: stretch;
  justify-content: stretch;
}

.characters-side,
.traits-side {
  flex: 1 1 0;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  align-items: stretch;
  justify-content: center;
  max-height: none;
  overflow: visible;
}

.character-card,
.trait-card {
  background: white;
  border: 2px solid var(--primary-color);
  border-radius: 8px;
  padding: 0.5rem 0.7rem;
  cursor: pointer;
  transition: all 0.2s cubic-bezier(.4,2,.6,1);
  min-width: 260px;
  max-width: 400px;
  font-size: 0.95rem;
  min-height: 38px;
  box-sizing: border-box;
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  overflow: hidden;
  position: relative;
}

.character-card {
  /* Balkenfarbe wird inline per :style gesetzt */
}

.trait-card {
  /* Balkenfarbe wird inline per :style gesetzt */
}

.character-card:hover,
.trait-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}

.character-card.selected,
.trait-card.selected {
  background: var(--primary-color);
  color: white;
}

.character-card.matched,
.trait-card.matched {
  opacity: 1;
  cursor: default;
  border-width: 3px;
  /* Die Farbe kommt per :style aus Vue */
}

.character-content,
.trait-content {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 100%;
  gap: 0.4rem;
  text-align: center;
  overflow: hidden;
}

.character-content h4,
.trait-content p {
  display: inline-block;
  vertical-align: middle;
  margin: 0;
  white-space: normal;
  word-break: break-word;
  max-width: 90%;
}

.character-icon,
.match-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  vertical-align: middle;
}

.game-over-message {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  background: white;
  padding: 1.5rem;
  border-radius: 12px;
  text-align: center;
  box-shadow: 0 4px 20px rgba(0,0,0,0.2);
  z-index: 10;
}

.game-over-message h3 {
  margin: 0 0 0.5rem 0;
  font-size: 1.3rem;
}

.game-over-message p {
  margin: 0 0 0.5rem 0;
  font-size: 1rem;
}

.book-hint {
  font-style: italic;
  color: var(--primary-color);
  margin-top: 1rem !important;
}

.restart-button {
  background: var(--primary-color);
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 8px;
  font-size: 1rem;
  cursor: pointer;
  transition: background-color 0.3s;
  margin-top: 1rem;
}

.restart-button:hover {
  background: var(--accent-color);
}

@media (max-width: 1200px) {
  .modal-content {
    width: 97%;
    max-width: 90vw;
    height: 70vh;
    min-height: 350px;
    padding: 1rem 0.7rem;
  }
  .character-card, .trait-card {
    min-width: 140px;
    max-width: 200px;
    font-size: 0.9rem;
    min-height: 32px;
  }
}

@media (max-width: 992px) {
  .modal-content {
    width: 99%;
    max-width: 99vw;
    height: 60vh;
    min-height: 250px;
    padding: 0.7rem 0.3rem;
  }
  .character-card, .trait-card {
    min-width: 120px;
    max-width: 170px;
    font-size: 0.85rem;
    min-height: 28px;
  }
}

@media (max-width: 768px) {
  .modal-content {
    width: 100vw;
    max-width: 100vw;
    height: 48vh;
    min-height: 120px;
    padding: 0.3rem 0.1rem;
  }
  .character-card, .trait-card {
    min-width: 90px;
    max-width: 120px;
    font-size: 0.8rem;
    min-height: 22px;
  }
}

@keyframes shake {
  0% { transform: translateX(0); }
  20% { transform: translateX(-6px); }
  40% { transform: translateX(6px); }
  60% { transform: translateX(-4px); }
  80% { transform: translateX(4px); }
  100% { transform: translateX(0); }
}

.shake {
  animation: shake 0.4s;
}
</style> 