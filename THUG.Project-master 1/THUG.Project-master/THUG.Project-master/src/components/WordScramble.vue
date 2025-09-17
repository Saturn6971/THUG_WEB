<template>
  <div class="emoji-story-flash">
    <div class="card">
      <h2>Emoji-Story-Flash</h2>
      <div class="emoji-block">{{ currentFlash.emojis }}</div>
      <div v-if="!revealed" class="guess-section">
        <input v-model="guess" placeholder="Was könnte passieren?" @keyup.enter="revealHint" class="guess-input" />
        <button @click="revealHint" class="reveal-btn">Tipp anzeigen</button>
      </div>
      <div v-else class="hint-section">
        <div class="teaser">{{ currentFlash.teaser }}</div>
        <button @click="nextFlash" class="next-btn">Nächste Emojis</button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'EmojiStoryFlash',
  data() {
    return {
      flashes: [
        {
          emojis: '🚓👧🏾💥',
          teaser: 'Was steckt hinter dieser Begegnung? Die Antwort findest du im Buch!'
        },
        {
          emojis: '👟🏃‍♂️❓',
          teaser: 'Ein Schuh, der alles verändert? Lies das Buch und finde es heraus!'
        },
        {
          emojis: '🎤📢✊🏾',
          teaser: 'Wer erhebt hier die Stimme? Entdecke es in der Geschichte!'
        },
        {
          emojis: '🏫🤫👀',
          teaser: 'Was wird in der Schule verschwiegen? Das Buch verrät mehr!'
        },
        {
          emojis: '👨‍👩‍👧‍👦🍔💬',
          teaser: 'Was wird am Esstisch besprochen? Finde es beim Lesen heraus!'
        },
        {
          emojis: '🚗🌃🔦',
          teaser: 'Eine Nachtfahrt mit Folgen? Die Auflösung findest du im Buch!'
        },
        {
          emojis: '💔🤝🏾❤️',
          teaser: 'Wer hält zusammen, wenn alles zerbricht? Das erfährst du nur beim Lesen!'
        }
      ],
      currentIndex: 0,
      guess: '',
      revealed: false
    }
  },
  computed: {
    currentFlash() {
      return this.flashes[this.currentIndex]
    }
  },
  methods: {
    revealHint() {
      this.revealed = true
    },
    nextFlash() {
      this.guess = ''
      this.revealed = false
      // Zufällige nächste Runde, aber nicht dieselbe wie vorher
      let next;
      do {
        next = Math.floor(Math.random() * this.flashes.length)
      } while (next === this.currentIndex && this.flashes.length > 1)
      this.currentIndex = next
    }
  }
}
</script>

<style scoped>
.emoji-story-flash {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 340px;
}
.card {
  background: #fff;
  border-radius: 24px;
  box-shadow: 0 4px 24px rgba(44,62,80,0.13);
  padding: 2.2rem 2.2rem 2.2rem 2.2rem;
  max-width: 420px;
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
}
.emoji-block {
  font-size: 2.6rem;
  margin: 1.2rem 0 1.6rem 0;
  letter-spacing: 0.3rem;
}
.guess-section {
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
}
.guess-input {
  font-size: 1.1rem;
  padding: 0.6rem 1.1rem;
  border-radius: 12px;
  border: 1.5px solid #bfc8d6;
  margin-bottom: 1.1rem;
  width: 90%;
  max-width: 320px;
}
.reveal-btn, .next-btn {
  font-size: 1.1rem;
  padding: 0.7rem 1.6rem;
  border-radius: 16px;
  border: none;
  background: #2d72d9;
  color: white;
  cursor: pointer;
  font-weight: bold;
  box-shadow: 0 2px 8px rgba(44,62,80,0.08);
  transition: background 0.18s, transform 0.18s;
  width: 90%;
  max-width: 320px;
  margin-bottom: 0.5rem;
}
.reveal-btn:hover, .next-btn:hover {
  background: #1a4e8a;
  transform: translateY(-2px) scale(1.04);
}
.hint-section {
  margin-top: 1.2rem;
  text-align: center;
}
.teaser {
  font-size: 1.13rem;
  color: #2c3e50;
  margin-bottom: 1.2rem;
}
</style> 