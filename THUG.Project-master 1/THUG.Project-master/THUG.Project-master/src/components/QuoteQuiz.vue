<template>
  <div class="quote-quiz-modal" v-if="showModal" @click.self="closeModal">
    <div class="modal-content">
      <button class="close-button" @click="closeModal">&times;</button>
      <h2>Wer sagt das?</h2>
      <p class="game-description">Ordne das Zitat der richtigen Figur aus "The Hate U Give" zu!</p>
      <div v-if="!gameOver">
        <div class="quote-block">
          <p class="quote">"{{ currentQuestion.quote }}"</p>
        </div>
        <div class="choices">
          <button v-for="(char, idx) in currentQuestion.choices" :key="idx" @click="selectAnswer(char)" :class="{selected: selected === char, correct: showResult && char === currentQuestion.answer, wrong: showResult && selected === char && char !== currentQuestion.answer}" class="choice-btn">
            {{ char }}
          </button>
        </div>
        <div v-if="showResult" class="feedback">
          <span v-if="selected === currentQuestion.answer">Richtig! 🎉</span>
          <span v-else>Leider falsch. Richtige Antwort: {{ currentQuestion.answer }}</span>
          <div class="explanation">{{ currentQuestion.explanation }}</div>
          <button @click="nextQuestion" class="next-btn">Weiter</button>
        </div>
      </div>
      <div v-else class="game-over">
        <h3>Fertig!</h3>
        <p>Du hast {{ score }} von {{ questions.length }} richtig beantwortet.</p>
        <button @click="restartGame" class="restart-btn">Nochmal spielen</button>
      </div>
    </div>
  </div>
</template>
<script>
export default {
  name: 'QuoteQuiz',
  data() {
    return {
      showModal: false,
      questions: [
        {
          quote: "Sometimes you can do everything right and things will still go wrong.",
          choices: ["Starr", "Khalil", "Maverick", "Hailey"],
          answer: "Khalil",
          explanation: "Khalil steht für Durchhaltevermögen und Hoffnung trotz Rückschlägen."
        },
        {
          quote: "Brave doesn't mean you're not scared. It means you go on even though you're scared.",
          choices: ["Maverick", "Starr", "Lisa", "Seven"],
          answer: "Maverick",
          explanation: "Maverick ist Starrs Vater und ein Vorbild für Mut."
        },
        {
          quote: "What's the point of having a voice if you're gonna be silent in those moments you shouldn't be?",
          choices: ["Starr", "Khalil", "Hailey", "Chris"],
          answer: "Starr",
          explanation: "Starr lernt, ihre Stimme zu nutzen und für das Richtige einzustehen."
        }
      ],
      current: 0,
      selected: null,
      showResult: false,
      score: 0,
      gameOver: false
    }
  },
  computed: {
    currentQuestion() {
      return this.questions[this.current]
    }
  },
  methods: {
    showQuiz() {
      this.showModal = true
      this.restartGame()
    },
    closeModal() {
      this.showModal = false
    },
    selectAnswer(char) {
      if (this.showResult) return
      this.selected = char
      this.showResult = true
      if (char === this.currentQuestion.answer) this.score++
    },
    nextQuestion() {
      if (this.current === this.questions.length - 1) {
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
      this.score = 0
      this.gameOver = false
    }
  }
}
</script>
<style scoped>
.quote-quiz-modal {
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
.quote-block {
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
.choice-btn {
  background: var(--primary-color);
  color: white;
  border: none;
  border-radius: 8px;
  padding: 0.8rem 1.2rem;
  font-size: 1rem;
  cursor: pointer;
  transition: background 0.2s;
}
.choice-btn.selected {
  background: var(--secondary-color);
}
.choice-btn.correct {
  background: #4CAF50;
}
.choice-btn.wrong {
  background: #f44336;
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