<template>
  <div class="censorship-quiz-modal" v-if="showModal" @click.self="closeModal">
    <div class="modal-content" :class="{ shake: shakeWrong }">
      <button class="close-button" @click="closeModal">&times;</button>
      <h2>Zensur-Detektiv</h2>
      <p class="game-description">Finde heraus, warum "The Hate U Give" gebannt wurde!</p>
      <div v-if="!gameOver">
        <div class="question-block">
          <h3>Frage {{ currentIndex + 1 }} von {{ questions.length }}</h3>
          <p class="question">{{ currentQuestion.text }}</p>
        </div>
        <div class="choices">
          <button v-for="(choice, idx) in shuffledChoices" :key="idx" @click="selectAnswer(idx)" :class="[ 'choice-btn', {selected: selected === idx, correct: showResult && idx === correctIndex, wrong: showResult && selected === idx && idx !== correctIndex, shake: shakeWrong && selected === idx && idx !== correctIndex } ]">
            {{ choice }}
          </button>
        </div>
        <div v-if="showResult" class="feedback">
          <span v-if="selected === correctIndex">Richtig! 🎉</span>
          <span v-else>Leider falsch. Richtige Antwort: {{ shuffledChoices[correctIndex] }}</span>
          <div class="explanation">{{ currentQuestion.explanation }}</div>
        </div>
        <div class="next-btn-wrapper">
          <button
            class="next-btn"
            :disabled="!showResult"
            :class="{ disabled: !showResult }"
            @click="showResult ? nextQuestion() : null"
          >
            Weiter
          </button>
        </div>
      </div>
      <div v-else class="game-over">
        <h3>Fertig!</h3>
        <p>Du hast {{ score }} von {{ questions.length }} richtig beantwortet.</p>
        <div class="result-message">Bücher werden oft aus Angst vor unbequemen Wahrheiten gebannt. Bleib neugierig!</div>
        <button @click="restartGame" class="restart-btn">Nochmal spielen</button>
      </div>
    </div>
  </div>
</template>

<script>
function shuffleArray(arr) {
  // Fisher-Yates Shuffle
  const a = arr.slice();
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}
export default {
  name: 'CensorshipQuiz',
  data() {
    return {
      showModal: false,
      questions: [
        {
          text: 'Starr berichtet von Polizeigewalt gegen Schwarze in ihrer Nachbarschaft. Warum könnte das Buch wegen dieser Szene gebannt werden?',
          choices: [
            'Es thematisiert Rassismus und Polizeigewalt',
            'Es enthält zu viele Schimpfwörter',
            'Es ist zu traurig',
            'Es ist zu lang'
          ],
          answer: 0,
          explanation: 'Bücher, die Rassismus und Polizeigewalt offen ansprechen, werden in manchen Regionen als "zu politisch" oder "spaltend" empfunden und deshalb gebannt.'
        },
        {
          text: 'Im Buch wird offen über Drogen, Gangs und Armut gesprochen. Warum ist das problematisch für manche Schulen?',
          choices: [
            'Es könnte als schlechtes Vorbild gelten',
            'Es ist zu spannend',
            'Es ist zu realistisch',
            'Es ist zu teuer'
          ],
          answer: 0,
          explanation: 'Viele Schulen fürchten, dass solche Themen Jugendliche "auf falsche Gedanken bringen" oder Eltern beunruhigen.'
        },
        {
          text: 'Das Buch enthält einige Schimpfwörter und Umgangssprache. Warum wird das kritisiert?',
          choices: [
            'Die Sprache gilt als unangemessen für Jugendliche',
            'Es ist zu schwer zu lesen',
            'Es ist zu kurz',
            'Es ist zu altmodisch'
          ],
          answer: 0,
          explanation: 'Viele Eltern und Schulen lehnen Bücher mit Schimpfwörtern ab, auch wenn sie die Realität widerspiegeln.'
        },
        {
          text: 'Starr engagiert sich politisch und ruft zu Protesten auf. Warum könnte das Buch deshalb gebannt werden?',
          choices: [
            'Es wird als "zu politisch" oder "aufwieglerisch" empfunden',
            'Es ist zu langweilig',
            'Es ist zu romantisch',
            'Es ist zu teuer'
          ],
          answer: 0,
          explanation: 'Bücher, die zu Protest oder politischem Engagement ermutigen, werden manchmal als Gefahr für die "Ordnung" gesehen.'
        },
        {
          text: 'Das Buch zeigt, wie Starr zwischen zwei Welten lebt und ihre Identität sucht. Warum ist das für manche ein Problem?',
          choices: [
            'Es fordert zum Nachdenken über Identität und Gesellschaft auf',
            'Es ist zu lustig',
            'Es ist zu alt',
            'Es ist zu kurz'
          ],
          answer: 0,
          explanation: 'Bücher, die Jugendliche zum Nachdenken über ihre Rolle in der Gesellschaft anregen, werden manchmal als unbequem empfunden.'
        }
      ],
      currentIndex: 0,
      selected: null,
      showResult: false,
      score: 0,
      gameOver: false,
      shuffledChoices: [],
      correctIndex: null,
      shakeWrong: false
    }
  },
  computed: {
    currentQuestion() {
      return this.questions[this.currentIndex]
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
    shuffleChoices() {
      // mische die Antworten und merke dir, wo die richtige ist
      const arr = this.currentQuestion.choices.map((c, i) => ({ c, i }));
      const shuffled = shuffleArray(arr);
      this.shuffledChoices = shuffled.map(x => x.c);
      this.correctIndex = shuffled.findIndex(x => x.i === this.currentQuestion.answer);
    },
    selectAnswer(idx) {
      if (this.showResult) return
      this.selected = idx
      this.showResult = true
      if (idx === this.correctIndex) {
        this.score++
      } else {
        this.shakeWrong = true;
        setTimeout(() => { this.shakeWrong = false }, 500);
      }
    },
    nextQuestion() {
      if (this.currentIndex === this.questions.length - 1) {
        this.gameOver = true
      } else {
        this.currentIndex++
        this.selected = null
        this.showResult = false
        this.shuffleChoices()
      }
    },
    restartGame() {
      this.currentIndex = 0
      this.selected = null
      this.showResult = false
      this.score = 0
      this.gameOver = false
      this.shuffleChoices()
    }
  },
  mounted() {
    this.shuffleChoices()
  },
  watch: {
    showModal(val) {
      if (val) this.shuffleChoices()
    }
  }
}
</script>

<style scoped>
.censorship-quiz-modal {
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
  padding: 2.8rem 2.8rem 2.8rem 2.8rem;
  border-radius: 32px;
  max-width: 700px;
  width: 99vw;
  min-width: 320px;
  min-height: 600px;
  max-height: 90vh;
  position: relative;
  box-shadow: 0 12px 48px rgba(44,62,80,0.18);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  overflow: visible;
  transition: box-shadow 0.18s;
}
.modal-content.shake {
  animation: shake 0.5s;
}
@keyframes shake {
  10%, 90% { transform: translateX(-2px); }
  20%, 80% { transform: translateX(4px); }
  30%, 50%, 70% { transform: translateX(-8px); }
  40%, 60% { transform: translateX(8px); }
  100% { transform: none; }
}
.choice-btn.shake {
  animation: shake 0.5s;
}
.close-button {
  position: absolute;
  top: 1.2rem;
  right: 1.2rem;
  background: none;
  border: none;
  font-size: 2rem;
  cursor: pointer;
  color: var(--dark-color);
  padding: 0.5rem;
  line-height: 1;
  z-index: 10;
}
.game-description {
  text-align: center;
  margin-bottom: 1.5rem;
  color: #666;
  font-size: 1.1rem;
}
.question-block {
  margin-bottom: 1.2rem;
  text-align: center;
}
.question {
  font-size: 1.15rem;
  color: #2c3e50;
  margin-bottom: 0.7rem;
}
.choices {
  display: flex;
  flex-direction: column;
  gap: 1.1rem;
  width: 100%;
  align-items: center;
}
.choice-btn {
  font-size: 1.1rem;
  padding: 0.7rem 1.2rem;
  border-radius: 16px;
  border: none;
  background: #f2f2f2;
  cursor: pointer;
  transition: background 0.18s, box-shadow 0.18s, transform 0.18s;
  margin: 0 auto;
  width: 90%;
  max-width: 420px;
}
.choice-btn.selected {
  background: #e67e22;
  color: #fff;
}
.choice-btn.correct {
  background: #27ae60;
  color: #fff;
  border-color: #27ae60;
}
.choice-btn.wrong {
  background: #e74c3c;
  color: #fff;
  border-color: #e74c3c;
}
.feedback {
  margin-bottom: 1.2rem;
  text-align: center;
}
.explanation {
  margin-top: 0.7rem;
  color: #666;
  font-size: 1.02rem;
}
.next-btn-wrapper {
  min-height: 3.2rem;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  margin-top: 1.2rem;
}
.next-btn {
  margin-top: 0;
  font-size: 1.1rem;
  padding: 0.7rem 1.6rem;
  border-radius: 16px;
  border: none;
  background: #2d72d9;
  color: white;
  cursor: pointer;
  font-weight: bold;
  box-shadow: 0 2px 8px rgba(44,62,80,0.08);
  transition: background 0.18s, transform 0.18s, color 0.18s;
  width: 90%;
  max-width: 420px;
  display: block;
  margin-left: auto;
  margin-right: auto;
}
.next-btn.disabled,
.next-btn:disabled {
  background: #bfc8d6;
  color: #e6e6e6;
  cursor: not-allowed;
  pointer-events: none;
}
.game-over {
  text-align: center;
  margin-top: 1.2rem;
}
.result-message {
  margin-top: 1.1rem;
  color: #e67e22;
  font-weight: 600;
}
.restart-btn {
  background: #e67e22;
  color: #fff;
  border: none;
  border-radius: 18px;
  padding: 0.5rem 1.3rem;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  box-shadow: 0 2px 8px rgba(230,126,34,0.13);
  transition: background 0.18s, transform 0.18s;
  outline: none;
}
.restart-btn:hover {
  background: #ffb347;
  color: #2c3e50;
  transform: translateY(-2px) scale(1.04);
}
</style> 