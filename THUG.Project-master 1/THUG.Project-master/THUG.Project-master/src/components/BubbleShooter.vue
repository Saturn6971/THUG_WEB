<template>
  <div class="bubble-shooter-container">
    <div class="bubble-grid" @click="onGridClick" @touchstart="onGridTouch">
      <div v-for="(row, rowIndex) in grid" :key="rowIndex" class="bubble-row">
        <div v-for="(bubble, colIndex) in row" :key="colIndex" class="bubble-cell">
          <span v-if="bubble" :class="'bubble bubble-' + bubble">{{ bubbleEmojis[bubble] }}</span>
        </div>
      </div>
      <div class="shooter-arrow" :style="arrowStyle"></div>
      <div class="shooter-bubble" :style="shooterBubbleStyle">{{ bubbleEmojis[currentBubble] }}</div>
      <transition name="bubble-fly">
        <div v-if="flyingBubble" class="flying-bubble" :style="flyingBubbleStyle">{{ bubbleEmojis[flyingBubble.type] }}</div>
      </transition>
    </div>
    <div class="controls">
      <span>Punkte: {{ score }}</span>
      <button @click="resetGame">Neustart</button>
    </div>
    <div v-if="gameOver" class="game-over">Game Over! <button @click="resetGame">Nochmal!</button></div>
  </div>
</template>

<script>
// Einfache Bubble Shooter Logik, keine Physik, aber Spaßfaktor
const BUBBLE_TYPES = ['herz', 'faust', 'krone', 'buch', 'megafon'];
const BUBBLE_EMOJIS = {
  herz: '❤️',
  faust: '✊',
  krone: '👑',
  buch: '📚',
  megafon: '📣'
};
const ROWS = 8;
const COLS = 10;

function randomBubble() {
  return BUBBLE_TYPES[Math.floor(Math.random() * BUBBLE_TYPES.length)];
}

export default {
  name: 'BubbleShooter',
  data() {
    return {
      grid: [],
      currentBubble: randomBubble(),
      shooterX: COLS / 2,
      shooterAngle: 0,
      score: 0,
      gameOver: false,
      bubbleEmojis: BUBBLE_EMOJIS,
      flyingBubble: null, // { type, fromX, toX, toY }
      isAnimating: false
    };
  },
  computed: {
    shooterBubbleStyle() {
      return {
        left: `calc(${this.shooterX * 40 + 20}px - 20px)`
      };
    },
    arrowStyle() {
      return {
        left: `calc(${this.shooterX * 40 + 20}px - 2px)`,
        transform: `rotate(${this.shooterAngle}deg)`
      };
    },
    flyingBubbleStyle() {
      if (!this.flyingBubble) return {};
      const { fromX, toX, toY } = this.flyingBubble;
      const dx = (toX - fromX) * 40;
      return {
        left: `calc(${fromX * 40 + 20}px - 20px)`,
        transform: `translate(${dx}px, ${toY}px)`
      };
    }
  },
  mounted() {
    this.resetGame();
  },
  methods: {
    resetGame() {
      this.grid = [];
      for (let i = 0; i < ROWS; i++) {
        const row = [];
        for (let j = 0; j < COLS; j++) {
          row.push(null); // Startet leer
        }
        this.grid.push(row);
      }
      this.currentBubble = randomBubble();
      this.shooterX = Math.floor(COLS / 2);
      this.score = 0;
      this.gameOver = false;
      this.flyingBubble = null;
      this.isAnimating = false;
    },
    onGridClick(e) {
      if (this.gameOver || this.isAnimating) return;
      const rect = this.$el.querySelector('.bubble-grid').getBoundingClientRect();
      const x = e.clientX - rect.left;
      const col = Math.floor(x / 40);
      this.shootBubble(col);
    },
    onGridTouch(e) {
      if (this.gameOver || this.isAnimating) return;
      const touch = e.touches[0];
      const rect = this.$el.querySelector('.bubble-grid').getBoundingClientRect();
      const x = touch.clientX - rect.left;
      const col = Math.floor(x / 40);
      this.shootBubble(col);
    },
    shootBubble(targetCol) {
      // Finde die erste freie Zelle von unten nach oben
      let targetRow = null;
      for (let row = ROWS - 1; row >= 0; row--) {
        if (!this.grid[row][targetCol]) {
          targetRow = row;
          break;
        }
      }
      if (targetRow === null) return; // Spalte voll
      // Animation starten
      this.isAnimating = true;
      this.flyingBubble = {
        type: this.currentBubble,
        fromX: this.shooterX,
        toX: targetCol,
        toY: 340 - targetRow * 40 - 20 // Start unten, Zielzelle
      };
      setTimeout(() => {
        // Nach Animation Bubble ins Grid setzen
        this.grid[targetRow][targetCol] = this.currentBubble;
        this.flyingBubble = null;
        this.isAnimating = false;
        this.checkMatches(targetRow, targetCol);
        this.currentBubble = randomBubble();
        // Prüfe auf Game Over
        if (this.grid[0].some(cell => cell)) {
          this.gameOver = true;
        }
      }, 350);
    },
    checkMatches(row, col) {
      const type = this.grid[row][col];
      const visited = Array.from({ length: ROWS }, () => Array(COLS).fill(false));
      const toCheck = [[row, col]];
      const match = [];
      while (toCheck.length) {
        const [r, c] = toCheck.pop();
        if (r < 0 || r >= ROWS || c < 0 || c >= COLS) continue;
        if (visited[r][c]) continue;
        if (this.grid[r][c] !== type) continue;
        visited[r][c] = true;
        match.push([r, c]);
        toCheck.push([r-1, c], [r+1, c], [r, c-1], [r, c+1]);
      }
      if (match.length >= 3) {
        for (const [r, c] of match) {
          this.grid[r][c] = null;
        }
        this.score += match.length * 10;
      }
    }
  }
};
</script>

<style scoped>
.bubble-shooter-container {
  width: 420px;
  margin: 0 auto;
  background: #fffbe6;
  border-radius: 18px;
  box-shadow: 0 6px 24px rgba(230,126,34,0.13);
  padding: 1.2rem 1.2rem 2.2rem 1.2rem;
  position: relative;
  text-align: center;
}
.bubble-grid {
  position: relative;
  width: 400px;
  height: 340px;
  background: #ffe0b2;
  border-radius: 12px;
  margin-bottom: 1.2rem;
  cursor: pointer;
  overflow: visible;
}
.bubble-row {
  display: flex;
  flex-direction: row;
}
.bubble-cell {
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
}
.bubble {
  font-size: 2rem;
  width: 36px;
  height: 36px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  background: #fff;
  border: 2px solid #e67e22;
  box-shadow: 0 2px 8px rgba(230,126,34,0.13);
}
.shooter-bubble {
  position: absolute;
  bottom: -38px;
  width: 40px;
  height: 40px;
  left: 180px;
  font-size: 2.2rem;
  background: #fff;
  border: 2px solid #e67e22;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2;
  box-shadow: 0 2px 8px rgba(230,126,34,0.13);
}
.shooter-arrow {
  position: absolute;
  bottom: 0;
  width: 4px;
  height: 38px;
  background: #e67e22;
  left: 198px;
  border-radius: 2px;
  z-index: 1;
}
.controls {
  margin-bottom: 0.7rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1.2rem;
}
.game-over {
  color: #e67e22;
  font-size: 1.3rem;
  font-weight: bold;
  margin-top: 1.2rem;
}
.flying-bubble {
  position: absolute;
  bottom: -38px;
  width: 40px;
  height: 40px;
  font-size: 2.2rem;
  background: #fff;
  border: 2px solid #e67e22;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 3;
  box-shadow: 0 2px 8px rgba(230,126,34,0.13);
  transition: transform 0.33s cubic-bezier(.4,1.6,.4,1);
  left: 180px;
}
.bubble-fly-enter-active, .bubble-fly-leave-active {
  transition: opacity 0.33s;
}
.bubble-fly-enter, .bubble-fly-leave-to {
  opacity: 0;
}
</style> 