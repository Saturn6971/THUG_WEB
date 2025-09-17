<template>
  <div class="barometer-modal" v-if="showModal" @click.self="closeModal">
    <div class="modal-content">
      <button class="close-button" @click="closeModal">&times;</button>
      <h2>Gefühlsbarometer</h2>
      <p class="game-description">Wie würdest du dich entscheiden?</p>
      <div v-if="!gameOver">
        <div class="situation-block">
          <p>{{ currentSituation.situation }}</p>
        </div>
        <div class="choices">
          <button v-for="(option, idx) in currentSituation.options" :key="idx" @click="selectOption(option)" :class="{selected: selected === option}" class="option-btn">
            {{ option }}
          </button>
        </div>
        <div v-if="showResult" class="feedback">
          <span>So hat sich Starr gefühlt: <b>{{ currentSituation.starrFeeling }}</b></span>
          <button @click="nextSituation" class="next-btn">Weiter</button>
        </div>
      </div>
      <div v-else class="game-over">
        <h3>Danke fürs Mitmachen!</h3>
        <p>Jede Entscheidung ist individuell – entdecke, wie Starr im Buch mit ihren Gefühlen umgeht!</p>
        <button @click="restartGame" class="restart-btn">Nochmal spielen</button>
      </div>
    </div>
  </div>
</template>
<script>
export default {
  name: 'FeelingsBarometer',
  data() {
    return {
      showModal: false,
      situations: [
        {
          situation: 'Du bist Zeuge einer Ungerechtigkeit. Was tust du?',
          options: ['Sofort eingreifen', 'Erst beobachten', 'Jemanden um Hilfe bitten', 'Nichts tun'],
          starrFeeling: 'Sie war unsicher, aber hat schließlich ihre Stimme erhoben.'
        },
        {
          situation: 'Du musst dich zwischen Freundschaft und Ehrlichkeit entscheiden.',
          options: ['Ehrlich sein', 'Freundschaft schonen', 'Gar nichts sagen'],
          starrFeeling: 'Starr hat sich für Ehrlichkeit entschieden, auch wenn es schwer war.'
        },
        {
          situation: 'Du fühlst dich zwischen zwei Welten hin- und hergerissen. Wie gehst du damit um?',
          options: ['Ich bleibe mir selbst treu', 'Ich passe mich an', 'Ich ziehe mich zurück'],
          starrFeeling: 'Starr hat gelernt, zu sich selbst zu stehen.'
        }
      ],
      current: 0,
      selected: null,
      showResult: false,
      gameOver: false
    }
  },
  computed: {
    currentSituation() {
      return this.situations[this.current]
    }
  },
  methods: {
    showBarometer() {
      this.showModal = true
      this.restartGame()
    },
    closeModal() {
      this.showModal = false
    },
    selectOption(option) {
      if (this.showResult) return
      this.selected = option
      this.showResult = true
    },
    nextSituation() {
      if (this.current === this.situations.length - 1) {
        this.gameOver = true
      } else {
        this.current++
        this.selected = null
        this.showResult = false
      }
    },
    restartGame() {
      this.current = 0
      this.selected = null
      this.showResult = false
      this.gameOver = false
    }
  }
}
</script>
<style scoped>
.barometer-modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0,0,0,0.8);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 2000;
}
.modal-content {
  background: white;
  padding: 2rem;
  border-radius: 18px;
  max-width: 500px;
  width: 90%;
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
}
.game-description {
  text-align: center;
  margin-bottom: 1.5rem;
  color: #666;
}
.situation-block {
  background: var(--light-color);
  padding: 1.2rem;
  border-radius: 10px;
  margin-bottom: 1.5rem;
  text-align: center;
  font-size: 1.1rem;
}
.choices {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  margin-bottom: 1.5rem;
}
.option-btn {
  background: var(--primary-color);
  color: white;
  border: none;
  border-radius: 8px;
  padding: 0.8rem 1.2rem;
  font-size: 1rem;
  cursor: pointer;
  transition: background 0.2s;
}
.option-btn.selected {
  background: var(--secondary-color);
}
.feedback {
  text-align: center;
  margin-bottom: 1.5rem;
}
.next-btn, .restart-btn {
  background: var(--accent-color);
  color: white;
  border: none;
  border-radius: 8px;
  padding: 0.7rem 1.5rem;
  font-size: 1rem;
  cursor: pointer;
  margin-top: 1rem;
}
.next-btn:hover, .restart-btn:hover {
  background: var(--primary-color);
}
.game-over {
  text-align: center;
}
</style> 