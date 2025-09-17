<template>
  <div class="memory-container" v-if="isVisible">
    <div class="memory-content">
      <button class="close-button" @click="closeMemory">&times;</button>
      <h2>Zitat-Memory</h2>
      <p class="memory-description">Finde die passenden Zitate und ihre Bedeutung!</p>
      
      <div class="memory-stats">
        <p>Versuche: {{ moves }}</p>
        <p>Gefunden: {{ matchedPairs }} von {{ totalPairs }}</p>
      </div>
      
      <div class="memory-grid" :class="{ 'disabled': isChecking }">
        <div 
          v-for="(card, index) in cards" 
          :key="index"
          class="memory-card"
          :class="{ 
            'flipped': card.isFlipped,
            'matched': card.isMatched
          }"
          @click="flipCard(index)"
        >
          <div class="card-inner">
            <div class="card-front">
              <span class="card-number">{{ index + 1 }}</span>
            </div>
            <div class="card-back">
              <p>{{ card.content }}</p>
            </div>
          </div>
        </div>
      </div>
      
      <div v-if="gameCompleted" class="game-completed">
        <h3>Glückwunsch!</h3>
        <p>Du hast alle Paare in {{ moves }} Versuchen gefunden!</p>
        <button @click="restartGame" class="restart-button">Noch einmal spielen</button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'QuoteMemory',
  data() {
    return {
      isVisible: false,
      moves: 0,
      matchedPairs: 0,
      isChecking: false,
      gameCompleted: false,
      cards: [],
      flippedCards: [],
      quotes: [
        {
          quote: "Sometimes you can do everything right and things will still go wrong.",
          meaning: "Manchmal geht alles schief, auch wenn man alles richtig macht."
        },
        {
          quote: "What's the point of having a voice if you're gonna be silent in those moments you shouldn't be?",
          meaning: "Was bringt es, eine Stimme zu haben, wenn man in den Momenten schweigt, in denen man sprechen sollte?"
        },
        {
          quote: "I can't change where I come from or what I've been through, so why should I be ashamed of what makes me, me?",
          meaning: "Ich kann nicht ändern, woher ich komme oder was ich erlebt habe, warum sollte ich mich also für das schämen, was mich ausmacht?"
        },
        {
          quote: "Brave doesn't mean you're not scared. It means you go on even though you're scared.",
          meaning: "Mutig sein bedeutet nicht, keine Angst zu haben. Es bedeutet, trotz der Angst weiterzumachen."
        }
      ]
    }
  },
  computed: {
    totalPairs() {
      return this.quotes.length
    }
  },
  methods: {
    showMemory() {
      this.isVisible = true
      this.initializeGame()
    },
    closeMemory() {
      this.isVisible = false
    },
    initializeGame() {
      // Erstelle Kartenpaare
      this.cards = []
      this.quotes.forEach((item, index) => {
        this.cards.push({
          content: item.quote,
          isFlipped: false,
          isMatched: false,
          pairId: index
        })
        this.cards.push({
          content: item.meaning,
          isFlipped: false,
          isMatched: false,
          pairId: index
        })
      })
      
      // Mische die Karten
      this.shuffleCards()
      
      // Reset Spielstatus
      this.moves = 0
      this.matchedPairs = 0
      this.gameCompleted = false
      this.flippedCards = []
    },
    shuffleCards() {
      for (let i = this.cards.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [this.cards[i], this.cards[j]] = [this.cards[j], this.cards[i]]
      }
    },
    flipCard(index) {
      if (this.isChecking || this.cards[index].isFlipped || this.cards[index].isMatched) return
      
      this.cards[index].isFlipped = true
      this.flippedCards.push(index)
      
      if (this.flippedCards.length === 2) {
        this.moves++
        this.isChecking = true
        this.checkMatch()
      }
    },
    checkMatch() {
      const [index1, index2] = this.flippedCards
      const card1 = this.cards[index1]
      const card2 = this.cards[index2]
      
      if (card1.pairId === card2.pairId) {
        card1.isMatched = true
        card2.isMatched = true
        this.matchedPairs++
        
        if (this.matchedPairs === this.totalPairs) {
          this.gameCompleted = true
        }
      } else {
        setTimeout(() => {
          card1.isFlipped = false
          card2.isFlipped = false
        }, 1000)
      }
      
      setTimeout(() => {
        this.flippedCards = []
        this.isChecking = false
      }, 1000)
    },
    restartGame() {
      this.initializeGame()
    }
  }
}
</script>

<style scoped>
.memory-container {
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

.memory-content {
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

.memory-description {
  text-align: center;
  margin-bottom: 2rem;
}

.memory-stats {
  display: flex;
  justify-content: space-around;
  margin-bottom: 2rem;
  font-weight: bold;
}

.memory-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1rem;
  margin-bottom: 2rem;
}

.memory-grid.disabled {
  pointer-events: none;
}

.memory-card {
  aspect-ratio: 3/4;
  perspective: 1000px;
  cursor: pointer;
}

.card-inner {
  position: relative;
  width: 100%;
  height: 100%;
  text-align: center;
  transition: transform 0.6s;
  transform-style: preserve-3d;
}

.memory-card.flipped .card-inner {
  transform: rotateY(180deg);
}

.card-front,
.card-back {
  position: absolute;
  width: 100%;
  height: 100%;
  backface-visibility: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 1rem;
  border-radius: 10px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.card-front {
  background: var(--primary-color);
  color: white;
}

.card-back {
  background: white;
  transform: rotateY(180deg);
  border: 2px solid var(--primary-color);
}

.card-number {
  font-size: 2rem;
  font-weight: bold;
}

.memory-card.matched .card-back {
  background: #4CAF50;
  color: white;
  border: none;
}

.game-completed {
  text-align: center;
  margin-top: 2rem;
}

.restart-button {
  background: var(--secondary-color);
  color: white;
  border: none;
  padding: 1rem 2rem;
  border-radius: 5px;
  cursor: pointer;
  transition: transform 0.3s;
  margin-top: 1rem;
}

.restart-button:hover {
  transform: scale(1.05);
}

@media (max-width: 768px) {
  .memory-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}
</style> 