<template>
  <div class="quiz-container" v-if="isVisible">
    <div class="quiz-content">
      <button class="close-button" @click="closeQuiz">&times;</button>
      <h2>Teste dein Wissen!</h2>
      
      <div v-if="!quizCompleted" class="quiz-section">
        <div class="question">
          <h3>Frage {{ currentQuestion + 1 }} von {{ questions.length }}</h3>
          <p>{{ questions[currentQuestion].question }}</p>
        </div>
        
        <div class="answers">
          <button 
            v-for="(answer, index) in questions[currentQuestion].answers" 
            :key="index"
            @click="checkAnswer(answer)"
            :class="{ 
              'selected': selectedAnswer === answer,
              'correct': showResult && answer === questions[currentQuestion].correct,
              'wrong': showResult && selectedAnswer === answer && answer !== questions[currentQuestion].correct
            }"
            class="answer-button"
          >
            {{ answer }}
          </button>
        </div>
        
        <div class="quiz-controls">
          <button 
            v-if="showResult" 
            @click="nextQuestion" 
            class="next-button"
          >
            {{ isLastQuestion ? 'Ergebnis anzeigen' : 'Nächste Frage' }}
          </button>
        </div>
      </div>
      
      <div v-else class="quiz-results">
        <h3>Quiz abgeschlossen!</h3>
        <p>Du hast {{ score }} von {{ questions.length }} Fragen richtig beantwortet!</p>
        <div class="result-message">
          {{ getResultMessage() }}
        </div>
        <button @click="restartQuiz" class="restart-button">Noch einmal spielen</button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'BookQuiz',
  data() {
    return {
      isVisible: false,
      currentQuestion: 0,
      selectedAnswer: null,
      showResult: false,
      score: 0,
      quizCompleted: false,
      questions: [
        {
          question: 'In welchen zwei Welten lebt Starr Carter?',
          answers: [
            'Armes schwarzes Viertel und weiße Privatschule',
            'Großstadt und Land',
            'USA und Kanada',
            'Schule und Zuhause'
          ],
          correct: 'Armes schwarzes Viertel und weiße Privatschule'
        },
        {
          question: 'Was passiert mit Khalil?',
          answers: [
            'Er wird von einem Polizisten erschossen',
            'Er zieht in eine andere Stadt',
            'Er wird krank',
            'Er geht zur Universität'
          ],
          correct: 'Er wird von einem Polizisten erschossen'
        },
        {
          question: 'Was ist "The Hate U Give" ein Akronym für?',
          answers: [
            'THUG',
            'THUS',
            'THAT',
            'THINK'
          ],
          correct: 'THUG'
        },
        {
          question: 'Was lehrt Starrs Vater sie über ihre Identität?',
          answers: [
            'Stolz auf ihre Herkunft zu sein',
            'Sich anzupassen',
            'Andere zu imitieren',
            'Sich zu verstecken'
          ],
          correct: 'Stolz auf ihre Herkunft zu sein'
        }
      ]
    }
  },
  computed: {
    isLastQuestion() {
      return this.currentQuestion === this.questions.length - 1
    }
  },
  methods: {
    showQuiz() {
      this.isVisible = true
      this.restartQuiz()
    },
    closeQuiz() {
      this.isVisible = false
    },
    checkAnswer(answer) {
      if (this.showResult) return
      
      this.selectedAnswer = answer
      this.showResult = true
      
      if (answer === this.questions[this.currentQuestion].correct) {
        this.score++
      }
    },
    nextQuestion() {
      if (this.isLastQuestion) {
        this.quizCompleted = true
      } else {
        this.currentQuestion++
        this.selectedAnswer = null
        this.showResult = false
      }
    },
    restartQuiz() {
      this.currentQuestion = 0
      this.selectedAnswer = null
      this.showResult = false
      this.score = 0
      this.quizCompleted = false
    },
    getResultMessage() {
      const percentage = (this.score / this.questions.length) * 100
      if (percentage === 100) return 'Perfekt! Du kennst das Buch sehr gut!'
      if (percentage >= 75) return 'Sehr gut! Du hast ein gutes Verständnis der Geschichte!'
      if (percentage >= 50) return 'Gut! Du kennst die wichtigsten Aspekte!'
      return 'Lies das Buch noch einmal, um mehr zu erfahren!'
    }
  }
}
</script>

<style scoped>
.quiz-container {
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

.quiz-content {
  background: white;
  padding: 2rem;
  border-radius: 10px;
  max-width: 600px;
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

.question {
  margin-bottom: 2rem;
}

.answers {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.answer-button {
  background: var(--light-color);
  border: 2px solid var(--dark-color);
  padding: 1rem;
  border-radius: 5px;
  cursor: pointer;
  transition: all 0.3s;
  text-align: left;
}

.answer-button:hover {
  background: var(--secondary-color);
  color: white;
}

.answer-button.selected {
  background: var(--primary-color);
  color: white;
}

.answer-button.correct {
  background: #4CAF50;
  color: white;
}

.answer-button.wrong {
  background: #f44336;
  color: white;
}

.quiz-controls {
  margin-top: 2rem;
  text-align: center;
}

.next-button {
  background: var(--primary-color);
  color: white;
  border: none;
  padding: 1rem 2rem;
  border-radius: 5px;
  cursor: pointer;
  transition: transform 0.3s;
}

.next-button:hover {
  transform: scale(1.05);
}

.quiz-results {
  text-align: center;
}

.result-message {
  margin: 2rem 0;
  padding: 1rem;
  background: var(--light-color);
  border-radius: 5px;
  font-size: 1.2rem;
}

.restart-button {
  background: var(--secondary-color);
  color: white;
  border: none;
  padding: 1rem 2rem;
  border-radius: 5px;
  cursor: pointer;
  transition: transform 0.3s;
}

.restart-button:hover {
  transform: scale(1.05);
}
</style> 