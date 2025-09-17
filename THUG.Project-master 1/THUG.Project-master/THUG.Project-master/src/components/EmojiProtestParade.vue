<template>
  <div class="emoji-protest-content">
    <h2>Emoji Protest Parade</h2>
    <p class="game-description">
      Merke dir die Reihenfolge der Protest-Emojis und wiederhole sie!<br>
      <span class="info">Inspiriert von der Banned Books Week &amp; "The Hate U Give"</span>
    </p>
    <div v-if="!gameOver && !gameWon">
      <div class="emoji-sequence" :class="{ flashing: isFlashing }">
        <span v-for="(emoji, idx) in displaySequence" :key="idx" class="emoji-flash" :class="{ active: flashIndex === idx }">{{ emoji }}</span>
      </div>
      <div class="emoji-choices">
        <button v-for="(emoji, idx) in emojiSet" :key="emoji" class="emoji-btn" :disabled="isFlashing || inputLocked" @click="handleInput(emoji)" @touchstart.prevent="handleInput(emoji)">{{ emoji }}</button>
      </div>
      <div class="keyboard-hint">Tipp: Du kannst auch die Emojis per Tastatur eingeben!</div>
      <div class="score">Level: {{ level }} / {{ maxLevel }} | Richtige Folge: {{ score }}</div>
    </div>
    <div v-else-if="gameWon" class="win-screen">
      <h3 class="win-title">Geschafft!</h3>
      <div class="emoji-story-block">
        <span class="emoji-story">{{ emojiStory.join(' ') }}</span>
      </div>
      <div class="story-explanation-block">{{ storyExplanation }}</div>
      <button @click="restartGame" class="restart-btn">Nochmal spielen</button>
    </div>
    <div v-else class="game-over">
      <h3>Leider verloren!</h3>
      <p>Du hast Level {{ level }} erreicht.</p>
      <div class="result-message">Versuche es nochmal und knacke die Emoji-Geschichte!</div>
      <button @click="restartGame" class="restart-btn">Nochmal spielen</button>
    </div>
  </div>
</template>

<script>
const STORIES = [
  {
    emojis: ["✊", "📣", "📚", "❤️", "🚫"],
    explanation: `✊📣📚❤️🚫\n"Sometimes you can do everything right and things will still go wrong. The key is to never stop doing right."\nStarr erhebt ihre Faust (✊), ruft zum Protest (📣) für Bücher (📚) und Liebe (❤️) – gegen Zensur (🚫).`,
  },
  {
    emojis: ["🚓", "👧🏾", "💥", "😱", "🌑"],
    explanation: `🚓👧🏾💥😱🌑\n"I always said that if I saw it happen to somebody, I would have the loudest voice, making sure the world knew what went down. Now I am that person, and I'm too afraid to speak."\nEin einschneidendes Erlebnis in der Nacht – was passiert mit Starr? Lies weiter, um es zu erfahren!`,
  },
  {
    emojis: ["🏫", "🤫", "👀", "👟", "❓"],
    explanation: `🏫🤫👀👟❓\n"Funny how it works with white kids though. It's dope to be black until it's hard to be black."\nZwei Welten, viele Geheimnisse – was verbirgt Starr in der Schule? Finde es im Buch heraus!`,
  },
  {
    emojis: ["👨‍👩‍👧‍👦", "🍔", "💬", "❤️", "🏠"],
    explanation: `👨‍👩‍👧‍👦🍔💬❤️🏠\n"Family's supposed to be there for each other. That's what you're supposed to do."\nGemeinsame Gespräche am Esstisch – was gibt Starrs Familie Kraft? Entdecke es beim Lesen!`,
  },
  {
    emojis: ["🎤", "📢", "✊🏾", "🌟", "🕊️"],
    explanation: `🎤📢✊🏾🌟🕊️\n"What's the point of having a voice if you're gonna be silent in those moments you shouldn't be?"\nStarr findet ihre Stimme – wie inspiriert sie andere? Lass dich überraschen!`,
  },
];
const EMOJIS = ["✊", "📣", "📚", "❤️", "🚫"];
const MAX_LEVEL = 5;
function shuffle(arr) {
  const a = arr.slice();
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}
let storyOrder = shuffle([0,1,2,3,4]);
let storyIndex = 0;
export default {
  name: "EmojiProtestParade",
  data() {
    return {
      emojiSet: [],
      sequence: [],
      userInput: [],
      level: 1,
      score: 0,
      isFlashing: false,
      flashIndex: null,
      inputLocked: true,
      gameOver: false,
      gameWon: false,
      maxLevel: MAX_LEVEL,
      emojiStory: [],
      storyExplanation: '',
      chosenStory: null
    };
  },
  computed: {
    displaySequence() {
      if (this.isFlashing) return this.sequence.slice(0, this.level);
      return this.userInput.concat(Array(this.level - this.userInput.length).fill("?"));
    }
  },
  methods: {
    async startRound() {
      this.inputLocked = true;
      this.userInput = [];
      this.isFlashing = true;
      this.emojiSet = shuffle(this.sequence.slice());
      for (let i = 0; i < this.level; i++) {
        this.flashIndex = i;
        await this.sleep(600);
        this.flashIndex = null;
        await this.sleep(200);
      }
      this.isFlashing = false;
      this.inputLocked = false;
    },
    handleInput(emoji) {
      if (this.inputLocked) return;
      this.userInput.push(emoji);
      const currentIdx = this.userInput.length - 1;
      if (emoji !== this.sequence[currentIdx]) {
        this.gameOver = true;
        this.inputLocked = true;
        return;
      }
      if (this.userInput.length === this.level) {
        if (this.level === this.maxLevel) {
          this.gameWon = true;
          this.emojiStory = this.sequence.slice(0, this.maxLevel);
          this.storyExplanation = this.chosenStory.explanation;
          return;
        }
        this.score++;
        this.level++;
        setTimeout(() => this.startRound(), 800);
      }
    },
    handleKeydown(e) {
      if (this.inputLocked || this.gameOver || this.gameWon) return;
      const emoji = this.emojiSet.find(em => em === e.key);
      if (emoji) {
        this.handleInput(emoji);
      }
    },
    sleep(ms) {
      return new Promise(resolve => setTimeout(resolve, ms));
    },
    restartGame() {
      // Zyklisch durch alle 5 Geschichten, dann neu mischen
      if (storyIndex >= storyOrder.length) {
        storyOrder = shuffle([0,1,2,3,4]);
        storyIndex = 0;
      }
      this.chosenStory = STORIES[storyOrder[storyIndex]];
      storyIndex++;
      this.sequence = this.chosenStory.emojis.slice();
      this.emojiSet = shuffle(this.sequence.slice());
      this.userInput = [];
      this.level = 1;
      this.score = 0;
      this.gameOver = false;
      this.gameWon = false;
      this.emojiStory = [];
      this.storyExplanation = '';
      this.inputLocked = true;
      setTimeout(() => this.startRound(), 500);
    }
  },
  mounted() {
    window.addEventListener('keydown', this.handleKeydown);
    this.restartGame();
  },
  beforeDestroy() {
    window.removeEventListener('keydown', this.handleKeydown);
  }
};
</script>

<style scoped>
.emoji-protest-content {
  width: 100%;
  max-width: 420px;
  min-width: 260px;
  min-height: 320px;
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  box-sizing: border-box;
  position: relative;
  margin: 0 auto;
  overflow: hidden;
}
.game-description {
  text-align: center;
  margin-bottom: 1.2rem;
  color: #666;
  font-size: 1.08rem;
}
.info {
  display: block;
  color: #e67e22;
  font-size: 1.05rem;
  margin-top: 0.7rem;
}
.emoji-sequence {
  display: flex;
  justify-content: center;
  gap: 1.1rem;
  margin-bottom: 1.1rem;
  min-height: 2.5rem;
  font-size: 2.1rem;
  user-select: none;
}
.emoji-flash {
  opacity: 0.5;
  transition: opacity 0.2s, transform 0.2s;
}
.emoji-flash.active {
  opacity: 1;
  transform: scale(1.25);
  text-shadow: 0 0 12px #e67e22;
}
.emoji-choices {
  display: flex;
  justify-content: center;
  gap: 1.1rem;
  margin-bottom: 1.1rem;
  flex-wrap: wrap;
}
.emoji-btn {
  font-size: 2rem;
  background: #fffbe6;
  border: 2px solid #e67e22;
  border-radius: 16px;
  padding: 0.5rem 1.1rem;
  cursor: pointer;
  transition: background 0.18s, transform 0.18s, border 0.18s;
  box-shadow: 0 2px 8px rgba(230,126,34,0.13);
  outline: none;
  margin: 0.2rem 0;
}
.emoji-btn:active, .emoji-btn:focus {
  background: #ffe0b2;
  border-color: #ffb347;
  transform: scale(1.12);
}
.emoji-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
.keyboard-hint {
  font-size: 1rem;
  color: #aaa;
  margin-bottom: 0.7rem;
}
.score {
  font-size: 1.08rem;
  color: #e67e22;
  margin-bottom: 0.5rem;
}
.game-over, .result-message, .story-explanation {
  text-align: center;
  margin-top: 1.1rem;
}
.emoji-story {
  font-size: 1.3em;
  letter-spacing: 0.2em;
  margin: 0.5em 0;
  display: inline-block;
}
.restart-btn {
  background: #e67e22;
  color: #fff;
  border: none;
  border-radius: 18px;
  padding: 0.7rem 1.5rem;
  font-size: 1.08rem;
  font-weight: 600;
  cursor: pointer;
  box-shadow: 0 2px 8px rgba(230,126,34,0.13);
  transition: background 0.18s, transform 0.18s;
  outline: none;
  margin-top: 1.1rem;
}
.restart-btn:hover {
  background: #ffb347;
  color: #2c3e50;
  transform: translateY(-2px) scale(1.04);
}
.win-screen {
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 1.2rem;
  margin-top: 1.2rem;
}
.win-title {
  font-size: 1.5rem;
  color: #e67e22;
  margin-bottom: 0.7rem;
  text-align: center;
}
.emoji-story-block {
  margin: 0.7rem 0 0.7rem 0;
  padding: 0.7rem 1.2rem;
  background: #fffbe6;
  border-radius: 16px;
  font-size: 2.1rem;
  font-weight: bold;
  letter-spacing: 0.18em;
  text-align: center;
  box-shadow: 0 2px 8px rgba(230,126,34,0.13);
}
.story-explanation-block {
  background: #f8f8f8;
  border-radius: 12px;
  padding: 1rem 1.2rem;
  font-size: 1.08rem;
  color: #444;
  text-align: center;
  margin-bottom: 0.7rem;
  white-space: pre-line;
}
@media (max-width: 600px) {
  .emoji-protest-content {
    padding: 1.2rem 0.5rem 1.2rem 0.5rem;
    max-width: 98vw;
    min-width: 0;
    min-height: 220px;
  }
  .emoji-sequence {
    font-size: 1.3rem;
    gap: 0.5rem;
    margin-bottom: 0.7rem;
  }
  .emoji-btn {
    font-size: 1.1rem;
    padding: 0.3rem 0.5rem;
    border-radius: 10px;
  }
  .game-description {
    font-size: 0.95rem;
  }
  .score {
    font-size: 0.95rem;
  }
}
</style> 