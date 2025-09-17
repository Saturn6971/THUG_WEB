<script>
import StoryChoice from './components/StoryChoice.vue'
import CharacterInfo from './components/CharacterInfo.vue'
import MemoryGame from './components/MemoryGame.vue'
import EmojiProtestParade from './components/EmojiProtestParade.vue'
import TimelineGame from './components/TimelineGame.vue'
import QuoteQuiz from './components/QuoteQuiz.vue'
import CensorshipQuiz from './components/CensorshipQuiz.vue'
import Thug from './components/Thug.vue'

export default {
  name: 'App',
  components: {
    StoryChoice,
    CharacterInfo,
    MemoryGame,
    EmojiProtestParade,
    TimelineGame,
    QuoteQuiz,
    CensorshipQuiz,
    Thug
  },
  data() {
    return {
      showBookModal: false,
      showCharacterModal: false,
      showInteractionResult: false,
      showStoryChoice: false,
      showMemoryGame: false,
      showEmojiProtestParade: false,
      showTimeline: false,
      showBlastBlock: false,
      showCensorshipQuiz: false,
      selectedCharacter: null,
      currentInteraction: null,
      currentStory: null,
      characters: [
        {
          id: 1,
          name: 'Starr Carter',
          role: 'Hauptfigur',
          image: '/images/starr.jpg',
          description: 'Eine 16-jährige Schülerin, die zwischen zwei Welten lebt. Nach dem Tod ihres Freundes Khalil muss sie sich entscheiden: Schweigen oder für Gerechtigkeit kämpfen? Die Geschichte zeigt, wie Starr lernt, ihre Stimme zu finden und für das Richtige einzustehen.',
          quote: 'I can\'t change where I come from or what I\'ve been through, so why should I be ashamed of what makes me, me?',
          interactions: [
            {
              text: 'Mit Starr über ihre Erfahrungen sprechen',
              title: 'Ein Gespräch mit Starr',
              description: 'Starr erzählt dir von den Herausforderungen, denen sie sich stellen musste, und wie sie gelernt hat, ihre Stimme zu finden.',
              consequence: 'Du verstehst besser, wie wichtig es ist, für das Richtige einzustehen.'
            },
            {
              text: 'Starr nach ihrem Zitat fragen',
              title: 'Starrs Weisheit',
              description: 'Starr teilt ihr berühmtes Zitat mit dir und erklärt, was es für sie bedeutet.',
              consequence: 'Du gewinnst Einblick in Starrs Persönlichkeit und ihre Einstellung zum Leben.'
            }
          ]
        },
        {
          id: 2,
          name: 'Khalil Harris',
          role: 'Starrs bester Freund',
          image: '/images/khalil.jpg',
          description: 'Ein junger Mann, der durch Polizeigewalt ums Leben kommt. Sein Tod wird zum Auslöser für Starrs Kampf für Gerechtigkeit.',
          quote: 'Sometimes you can do everything right and things will still go wrong. The key is to never stop doing right.',
          interactions: [
            {
              text: 'Über Khalils Leben sprechen',
              title: 'Khalils Geschichte',
              description: 'Du erfährst mehr über Khalils Leben und die Umstände, die zu seinem Tod führten.',
              consequence: 'Du verstehst die Tragik und Ungerechtigkeit seines Schicksals.'
            },
            {
              text: 'Khalils Zitat diskutieren',
              title: 'Khalils Weisheit',
              description: 'Khalil erklärt die Bedeutung seines Zitats und wie es sein Leben geprägt hat.',
              consequence: 'Du lernst eine wichtige Lebenslektion über Durchhaltevermögen.'
            }
          ]
        },
        {
          id: 3,
          name: 'Maverick Carter',
          role: 'Starrs Vater',
          image: '/images/maverick.jpg',
          description: 'Ein ehemaliger Gang-Mitglied, der sich für seine Familie und Community einsetzt. Er lehrt Starr wichtige Lektionen über Stärke und Verantwortung.',
          quote: 'Brave doesn\'t mean you\'re not scared. It means you go on even though you\'re scared.',
          interactions: [
            {
              text: 'Mit Maverick über seine Vergangenheit sprechen',
              title: 'Mavericks Geschichte',
              description: 'Maverick teilt seine Erfahrungen und wie er sich verändert hat.',
              consequence: 'Du lernst, dass Menschen sich ändern können und zweite Chancen verdienen.'
            },
            {
              text: 'Mavericks Zitat besprechen',
              title: 'Mavericks Definition von Mut',
              description: 'Maverick erklärt, was wahre Tapferkeit bedeutet und wie man sie im Alltag zeigt.',
              consequence: 'Du verstehst, dass Mut nicht die Abwesenheit von Angst ist, sondern das Handeln trotz Angst.'
            }
          ]
        }
      ]
    }
  },
  methods: {
    scrollToSection(sectionId) {
      const section = document.getElementById(sectionId)
      if (section) {
        section.scrollIntoView({ behavior: 'smooth' })
      }
    },
    startStory() {
      this.showStoryChoice = true
    },
    showCharacters() {
      this.$refs.characterInfo.showCharacters()
    },
    startQuiz() {
      // Wird durch MemoryGame ersetzt
    },
    startMemory() {
      this.$refs.memoryGame.showGame()
    },
    startEmojiProtestParade() {
      this.showEmojiProtestParade = true;
    },
    closeEmojiProtestParade() {
      this.showEmojiProtestParade = false;
    },
    openTimelineGame() {
      if (this.$refs.timelineGame && typeof this.$refs.timelineGame.showTimeline === 'function') {
        this.$refs.timelineGame.showTimeline();
      }
    },
    openQuoteQuiz() {
      if (this.$refs.quoteQuiz && typeof this.$refs.quoteQuiz.showQuiz === 'function') {
        this.$refs.quoteQuiz.showQuiz();
      }
    },
    openCensorshipQuiz() {
      if (this.$refs.censorshipQuiz && typeof this.$refs.censorshipQuiz.showQuiz === 'function') {
        this.$refs.censorshipQuiz.showQuiz();
      }
      this.showCensorshipQuiz = true;
    },
    showBookInfo() {
      this.showBookModal = true
    },
    closeBookModal() {
      this.showBookModal = false
    },
    showCharacterModal(character) {
      this.selectedCharacter = character
      this.showCharacterModal = true
    },
    closeCharacterModal() {
      this.showCharacterModal = false
    },
    handleInteraction(option) {
      this.currentInteraction = option
      this.showInteractionResult = true
    },
    closeInteractionResult() {
      this.showInteractionResult = false
    },
    closeStoryChoice() {
      this.showStoryChoice = false
    },
    makeChoice(choice) {
      // Implement the logic to handle the choice
      console.log('Choice made:', choice)
      this.closeStoryChoice()
    },
    openStoryChoice() {
      if (this.$refs.storyChoice && typeof this.$refs.storyChoice.showInstructions === 'function') {
        this.$refs.storyChoice.showInstructions();
      }
    },
    openMemoryGame() {
      if (this.$refs.memoryGame && typeof this.$refs.memoryGame.showInstructions === 'function') {
        this.$refs.memoryGame.showInstructions();
      }
    },
    openBlastBlock() {
      this.showBlastBlock = true;
    },
    closeBlastBlock() {
      this.showBlastBlock = false;
    },
    closeCensorshipQuiz() {
      this.showCensorshipQuiz = false;
    },
    openEmojiProtestParade() {
      this.showEmojiProtestParade = true;
    }
  }
}
</script>

<template>
  <div class="app">
    <main>
      <section class="hero" id="home">
        <div class="hero-content">
          <h1>The Hate U Give</h1>
          <p class="subtitle">Eine Geschichte über Mut, Freundschaft und Zivilcourage</p>
          <div class="banned-books-banner">
            <span class="banned-banner-icon">🚫</span>
            <span class="banned-banner-text"><strong>Banned Books Week:</strong> Dieses Buch ist in vielen Ländern und US-Staaten verboten.</span>
          </div>
          <button class="cta-button" @click="showBookInfo">Mehr erfahren</button>
        </div>
      </section>

      <!-- Buch Info Modal -->
      <div v-if="showBookModal" class="modal" @click.self="closeBookModal">
        <div class="modal-content">
          <button class="close-button" @click="closeBookModal">×</button>
          <div class="book-info">
            <div class="book-cover-img">
              <img src="/src/assets/thug.png" alt="The Hate U Give Buchcover" />
            </div>
            <div class="book-details">
              <h2>The Hate U Give</h2>
              <p class="book-summary">
                Starr lebt in zwei Welten: in ihrem armen, schwarzen Wohnviertel Garden Heights und in ihrer reichen, weißen Privatschule Williamson Prep. 
                Als ihr bester Freund Khalil von einem Polizisten erschossen wird, muss sie sich entscheiden: 
                Schweigen oder für Gerechtigkeit kämpfen? Die Geschichte zeigt, wie Starr lernt, ihre Stimme zu finden und für das Richtige einzustehen.
              </p>
              <div class="author-info">
                <h3>Über die Autorin</h3>
                <p>
                  Angie Thomas ist eine amerikanische Autorin, die sich in ihren Büchern mit wichtigen gesellschaftlichen Themen auseinandersetzt. 
                  Mit "The Hate U Give" hat sie einen wichtigen Beitrag zur Jugendbuchliteratur geleistet.
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>

      <section class="interactive-section" id="interactive">
        <h2>Entdecke das Buch spielerisch!</h2>
        <div class="interactive-grid">
          <button class="interactive-card" @click="openMemoryGame">
            <span class="card-icon">🧩</span>
            <span class="card-label">Charakter-Puzzle</span>
            <span class="card-description">Finde heraus, welche Eigenschaften zu welchen Figuren passen!</span>
          </button>
          <button class="interactive-card" @click="openTimelineGame">
            <span class="card-icon">⏳</span>
            <span class="card-label">Zeitstrahl</span>
            <span class="card-description">Erlebe die wichtigsten Stationen der Geschichte – neugierig machend, ohne Spoiler!</span>
          </button>
          <button class="interactive-card" @click="openStoryChoice">
            <span class="card-icon">🤔</span>
            <span class="card-label">Entscheide dich</span>
            <span class="card-description">Triff eine Entscheidung in einer Schlüsselszene und sieh, wie die Geschichte weitergeht!</span>
          </button>
          <button class="interactive-card" @click="openEmojiProtestParade">
            <span class="card-icon">📖</span>
            <span class="card-label">Emoji-Protest-Parade</span>
            <span class="card-description">Errate, was hinter den Emojis steckt – neugierig machend, ohne Spoiler!</span>
          </button>
          <button class="interactive-card" @click="openCensorshipQuiz">
            <span class="card-icon">🚫</span>
            <span class="card-label">Zensur-Detektiv</span>
            <span class="card-description">Warum wird das Buch gebannt? Finde es heraus!</span>
          </button>
          <button class="interactive-card" @click="openBlastBlock">
            <span class="card-icon">🎧</span>
            <span class="card-label">Hörbuch</span>
            <span class="card-description">Höre Kapitel aus THUG.</span>
          </button>
        </div>
      </section>

      <section class="censorship-section" id="censorship">
        <h2>Bücherzensur - Ein globales Problem</h2>
        <div class="censorship-grid">
          <div class="censorship-card">
            <span class="censorship-icon">🌍</span>
            <h3>Globales Phänomen</h3>
            <p>Bücherzensur ist ein weltweites Problem, das die Meinungsfreiheit und den Zugang zu Wissen einschränkt.</p>
          </div>
          
          <div class="censorship-card">
            <span class="censorship-icon">🎯</span>
            <h3>Betroffene Themen</h3>
            <p>Besonders betroffen sind Bücher über Rassismus, Diskriminierung, Sexualität und politische Konflikte.</p>
          </div>
          
          <div class="censorship-card">
            <span class="censorship-icon">🛡️</span>
            <h3>Formen der Zensur</h3>
            <p>Von offiziellen Verboten bis zu subtilen Formen der Unterdrückung - Zensur hat viele Gesichter.</p>
          </div>
          
          <div class="censorship-card">
            <span class="censorship-icon">💭</span>
            <h3>Auswirkungen</h3>
            <p>Zensur betrifft nicht nur Autoren, sondern vor allem Leser, denen wichtige Perspektiven vorenthalten werden.</p>
          </div>
        </div>
      </section>

      <!-- Character Interaction Modal -->
      <div v-if="showCharacterModal" class="modal" @click.self="closeCharacterModal">
        <div class="modal-content">
          <button class="close-button" @click="closeCharacterModal">×</button>
          <div class="character-interaction">
            <h2>{{ selectedCharacter.name }}</h2>
            <p>{{ selectedCharacter.description }}</p>
            <div class="interaction-options">
              <button 
                v-for="(option, index) in selectedCharacter.interactions" 
                :key="index"
                @click="handleInteraction(option)"
                class="interaction-button"
              >
                {{ option.text }}
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- Interaction Result Modal -->
      <div v-if="showInteractionResult" class="modal" @click.self="closeInteractionResult">
        <div class="modal-content">
          <button class="close-button" @click="closeInteractionResult">×</button>
          <div class="interaction-result">
            <h3>{{ currentInteraction.title }}</h3>
            <p>{{ currentInteraction.description }}</p>
            <div class="consequence" v-if="currentInteraction.consequence">
              <h4>Konsequenz:</h4>
              <p>{{ currentInteraction.consequence }}</p>
            </div>
            <button @click="closeInteractionResult" class="cta-button">Weiter</button>
          </div>
        </div>
      </div>

      <!-- Story Choice Modal -->
      <div v-if="showStoryChoice" class="modal" @click.self="closeStoryChoice">
        <div class="modal-content story-choice-content">
          <button class="close-button" @click="closeStoryChoice">×</button>
          <div class="story-choice">
            <h2>Entscheide dich</h2>
            <p class="story-context">{{ currentStory.context }}</p>
            <div class="choice-options">
              <button 
                v-for="(choice, index) in currentStory.choices" 
                :key="index"
                @click="makeChoice(choice)"
                class="choice-button"
              >
                {{ choice.text }}
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- Hörbuch Modal -->
      <div v-if="showBlastBlock" class="modal" @click.self="closeBlastBlock">
        <div class="modal-content">
          <button class="close-button" @click="closeBlastBlock">×</button>
          <Thug />
        </div>
      </div>

      <!-- CensorshipQuiz Modal -->
      <CensorshipQuiz ref="censorshipQuiz" />

      <!-- Emoji Protest Parade Modal -->
      <div v-if="showEmojiProtestParade" class="modal" @click.self="closeEmojiProtestParade">
        <div class="modal-content">
          <button class="close-button" @click="closeEmojiProtestParade">×</button>
          <EmojiProtestParade @close="closeEmojiProtestParade" />
        </div>
      </div>
    </main>
    <section id="banned-info" class="banned-info-section">
      <h2>Warum wurde "The Hate U Give" gebannt? <span>🚫📚</span></h2>
      <div class="banned-info-grid">
        <div class="banned-info-card">
          <span class="banned-info-emoji">🗣️</span>
          <h3>Sprache & Slang</h3>
          <p>Das Buch enthält authentische Jugendsprache, Slang und Kraftausdrücke, was in manchen Regionen als unangemessen gilt.</p>
        </div>
        <div class="banned-info-card">
          <span class="banned-info-emoji">👮‍♂️⚖️</span>
          <h3>Kritik an Polizei & Rassismus</h3>
          <p>Die offene Thematisierung von Polizeigewalt und Rassismus führte zu Kontroversen und Verboten.</p>
        </div>
        <div class="banned-info-card">
          <span class="banned-info-emoji">🔞</span>
          <h3>Erwachsene Themen</h3>
          <p>Gewalt, Drogen, Diskriminierung und Identität werden ehrlich behandelt – für manche zu direkt für Jugendliche.</p>
        </div>
        <div class="banned-info-card">
          <span class="banned-info-emoji">🌎🇺🇸</span>
          <h3>Wo wurde es gebannt?</h3>
          <p>USA: Texas, South Carolina, Florida, Pennsylvania, Georgia, Tennessee, Missouri, u.a.<br>Auch in anderen Ländern wurde das Buch zeitweise zensiert oder aus Bibliotheken entfernt.</p>
        </div>
      </div>
      <div class="banned-info-footer">Mehr dazu findest du im Buch selbst!</div>
    </section>
    <TimelineGame ref="timelineGame" />
    <QuoteQuiz ref="quoteQuiz" />
    <StoryChoice ref="storyChoice" :externalTrigger="true" />
    <MemoryGame ref="memoryGame" :externalTrigger="true" />

    <nav class="bottom-nav">
      <button class="nav-btn" @click="scrollToSection('home')">
        <span class="nav-icon">🏠</span>
        <span class="nav-label">Home</span>
      </button>
      <button class="nav-btn" @click="scrollToSection('interactive')">
        <span class="nav-icon">✨</span>
        <span class="nav-label">Interaktiv</span>
      </button>
      <button class="nav-btn" @click="scrollToSection('censorship')">
        <span class="nav-icon">🚫</span>
        <span class="nav-label">Zensur</span>
      </button>
      <button class="nav-btn" @click="scrollToSection('banned-info')">
        <span class="nav-icon">📚</span>
        <span class="nav-label">Banned Book</span>
      </button>
    </nav>
    <footer class="copyright-footer">
      <small>
        © 2024 Alle Rechte vorbehalten. Diese Website dient ausschließlich Bildungs- und Informationszwecken. Marken, Buchcover und Inhalte sind Eigentum der jeweiligen Rechteinhaber. Für Fehler oder Irrtümer wird keine Haftung übernommen. <span style="opacity:0.5;">Handgemacht mit viel Liebe und Code – von einem Einzelentwickler, der sich mit Schwarzmanns Nachnamen identifiziert.</span>
      </small>
    </footer>
  </div>
</template>

<style>
:root {
  --primary-color: #2c3e50;
  --secondary-color: #34495e;
  --accent-color: #e74c3c;
  --light-color: #ecf0f1;
  --dark-color: #2c3e50;
  --text-color: #2c3e50;
  --background-color: #f5f6fa;
  --button-color: #e67e22;
  --censorship-bg: #e67e22;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  overflow-x: hidden;
  width: 100%;
  position: relative;
  font-family: 'Poppins', sans-serif;
  background: var(--background-color);
  color: var(--text-color);
  line-height: 1.6;
}

/* Globale Styles */
.app {
  width: 100%;
  min-height: 100vh;
  margin: 0;
  padding: 0;
  background-color: var(--background-color);
  color: var(--text-color);
  font-family: 'Inter', sans-serif;
  display: flex;
  flex-direction: column;
  align-items: stretch;
  justify-content: center;
  overflow-x: hidden;
}

main {
  width: 100%;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  align-items: stretch;
  justify-content: center;
  padding-bottom: 110px;
  overflow-x: hidden;
}

/* Hero-Sektion (Startbildschirm) */
.hero {
  width: 100vw;
  min-height: 60vh;
  background: var(--primary-color);
  background-size: cover;
  background-position: center;
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
  color: white;
  padding: 4rem 2rem;
  margin: 0;
  position: relative;
  left: 50%;
  right: 50%;
  margin-left: -50vw;
  margin-right: -50vw;
  box-sizing: border-box;
}

/* Hero-Inhalte */
.hero-content {
  width: 100%;
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 2rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  z-index: 1;
  position: relative;
}

/* Haupttitel */
.hero h1 {
  font-size: 4rem;
  margin-bottom: 1rem;
  text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
  text-align: center;
}

/* Untertitel */
.subtitle {
  font-size: 1.8rem;
  margin-bottom: 2rem;
  text-shadow: 1px 1px 2px rgba(0,0,0,0.3);
  text-align: center;
  max-width: 800px;
  margin-left: auto;
  margin-right: auto;
}

/* Call-to-Action Button */
.cta-button {
  background: #ff8c00;  /* Orange color */
  color: white;
  padding: 0.9rem 2rem;
  border-radius: 30px;
  font-size: 1.2rem;
  font-weight: 600;
  border: none;
  cursor: pointer;
  transition: all 0.3s ease;
  text-decoration: none;
  display: inline-block;
  box-shadow: 0 4px 15px rgba(255, 140, 0, 0.3);
}

.cta-button:hover {
  background: #ffa500;  /* Lighter orange on hover */
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(255, 140, 0, 0.4);
}

/* Interaktive Sektion */
.interactive-section {
  width: 100%;
  padding: 4rem 2rem;
  margin: 0;
  background: var(--background-color);
  display: flex;
  flex-direction: column;
  align-items: stretch;
  justify-content: center;
}

/* Sektions-Titel */
.interactive-section h2 {
  text-align: center;
  font-size: 2.5rem;
  margin-bottom: 3rem;
  color: var(--dark-color);
  width: 100%;
}

/* Grid für interaktive Karten */
.interactive-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2rem;
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
  align-items: stretch;
}

/* Vereinheitlichte Styles für ALLE interaktiven Kacheln (Buttons & Komponenten) */
.interactive-card, .interactive-card.button-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: white;
  border-radius: 15px;
  padding: 2rem;
  box-shadow: 0 4px 16px rgba(0,0,0,0.1);
  transition: transform 0.3s ease;
  cursor: pointer;
  width: 100%;
  min-width: 0;
  max-width: 100%;
  height: 320px;
  min-height: 320px;
  max-height: 320px;
  gap: 1rem;
  position: relative;
  border: none;
  font-family: 'Inter', sans-serif;
  font-size: 1rem;
  color: var(--text-color);
  box-sizing: border-box;
  text-align: center;
}

.interactive-card .card-icon, .interactive-card .emoji, .interactive-card .icon, .interactive-card .icon-emoji {
  font-size: 3rem;
  margin-bottom: 1rem;
  display: block;
  line-height: 1;
}

.interactive-card .card-label {
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--dark-color);
  margin-bottom: 0.5rem;
  font-family: 'Inter', sans-serif;
  line-height: 1.2;
}

.interactive-card .card-description {
  font-size: 1rem;
  color: #666;
  text-align: center;
  font-family: 'Inter', sans-serif;
  font-weight: 400;
  line-height: 1.5;
  margin: 0;
}

.interactive-card:focus {
  outline: none;
}

.interactive-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 24px rgba(0,0,0,0.15);
}

.interactive-card.active {
  opacity: 0.3;
  pointer-events: none;
}

/* Zensur-Sektion */
.censorship-section {
  background: var(--background-color);
  padding: 4rem 2rem;
  text-align: center;
  width: 100%;
}

.censorship-section h2 {
  font-size: 2.5rem;
  margin-bottom: 3rem;
  color: var(--dark-color);
}

.censorship-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
}

.censorship-card {
  background: white;
  border-radius: 15px;
  padding: 2rem;
  box-shadow: 0 4px 16px rgba(0,0,0,0.1);
  transition: transform 0.3s ease;
}

.censorship-card:hover {
  transform: translateY(-5px);
}

.censorship-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
  display: block;
}

.censorship-card h3 {
  font-size: 1.5rem;
  color: var(--dark-color);
  margin-bottom: 1rem;
}

.censorship-card p {
  font-size: 1rem;
  color: #666;
  line-height: 1.6;
}

/* Untere Navigation */
.bottom-nav {
  position: fixed;
  bottom: 0;
  left: 0;
  width: 100%;
  background: var(--primary-color);
  display: flex;
  justify-content: space-around;
  padding: 0.3rem 0;
  box-shadow: 0 -2px 10px rgba(0,0,0,0.1);
  z-index: 1100;
}

.nav-btn {
  display: flex;
  flex-direction: column;
  align-items: center;
  background: none;
  border: none;
  padding: 0.3rem;
  cursor: pointer;
  transition: all 0.3s ease;
}

.nav-icon {
  font-size: 2.2rem;
  margin-bottom: 0.1rem;
}

.nav-label {
  font-size: 0.7rem;
  color: white;
}

.nav-btn:hover {
  transform: translateY(-2px);
}

/* Responsive Design */
@media (min-width: 1200px) {
  .interactive-grid {
    grid-template-columns: repeat(3, 1fr);
    max-width: 1200px;
  }
  
  .censorship-grid {
    grid-template-columns: repeat(4, 1fr);
    max-width: 1200px;
  }
}

@media (min-width: 769px) and (max-width: 1199px) {
  .interactive-grid {
    grid-template-columns: repeat(2, 1fr);
    max-width: 600px;
  }
  
  .censorship-grid {
    grid-template-columns: repeat(2, 1fr);
    max-width: 600px;
  }
  
  .hero h1 {
    font-size: 3rem;
  }
  
  .subtitle {
    font-size: 1.5rem;
  }
}

@media (max-width: 768px) {
  .interactive-grid,
  .censorship-grid {
    grid-template-columns: 1fr;
    padding: 0 1rem;
  }
  
  .interactive-card,
  .censorship-card {
    height: 220px;
    min-height: 220px;
    max-height: 220px;
  }
  
  .hero-content {
    padding: 0 1rem;
  }
  
  .hero h1 {
    font-size: 2.5rem;
  }
  
  .subtitle {
    font-size: 1.3rem;
  }
  
  .card-icon {
    font-size: 2.5rem;
  }
  
  .card-label {
    font-size: 1.3rem;
  }
  
  .censorship-icon {
    font-size: 2rem;
  }
  
  .censorship-card {
    padding: 1.5rem;
  }
  
  .bottom-nav {
    padding: 0.5rem 0;
  }
}

/* Modal Styles */
.modal {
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

.modal-content {
  background: white;
  padding: 2rem;
  border-radius: 20px;
  max-width: 1000px;
  width: 95%;
  max-height: 90vh;
  overflow-y: auto;
  position: relative;
  z-index: 1001;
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

.book-info {
  display: flex;
  gap: 2rem;
  align-items: flex-start;
}

.book-cover-img {
  width: 300px;
  height: 450px;
  background: var(--primary-color);
  border-radius: 10px;
  display: flex;
  justify-content: center;
  align-items: center;
  box-shadow: 0 4px 16px rgba(0,0,0,0.2);
  flex-shrink: 0;
  overflow: hidden;
}

.book-cover-img img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: 10px;
  display: block;
}

.book-details {
  flex: 1;
}

.book-details h2 {
  font-size: 2rem;
  color: var(--dark-color);
  margin-bottom: 1rem;
  text-align: left;
}

.book-summary {
  font-size: 1.1rem;
  line-height: 1.6;
  color: var(--text-color);
  margin-bottom: 2rem;
}

.author-info {
  background: var(--light-color);
  padding: 1.5rem;
  border-radius: 10px;
}

.author-info h3 {
  font-size: 1.3rem;
  color: var(--dark-color);
  margin-bottom: 1rem;
  text-align: left;
}

.author-info p {
  font-size: 1rem;
  line-height: 1.6;
  color: var(--text-color);
}

@media (max-width: 768px) {
  .book-info {
    flex-direction: column;
    align-items: center;
  }
  
  .book-cover-img {
    width: 220px;
    height: 330px;
    margin-bottom: 1rem;
  }
}

/* Character Modal Styles */
.character-interaction {
  text-align: center;
}

.character-interaction h2 {
  color: var(--primary-color);
  margin-bottom: 1rem;
  font-size: 2rem;
}

.character-interaction p {
  margin-bottom: 2rem;
  line-height: 1.6;
}

.interaction-options {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.interaction-button {
  background: var(--primary-color);
  color: white;
  padding: 1rem;
  border: none;
  border-radius: 10px;
  cursor: pointer;
  font-size: 1.1rem;
  transition: all 0.3s ease;
}

.interaction-button:hover {
  background: var(--primary-color-hover);
  transform: translateY(-2px);
}

.interaction-result {
  text-align: center;
}

.interaction-result h3 {
  color: var(--primary-color);
  margin-bottom: 1rem;
  font-size: 1.8rem;
}

.interaction-result p {
  margin-bottom: 1.5rem;
  line-height: 1.6;
}

.consequence {
  background: var(--light-color);
  padding: 1.5rem;
  border-radius: 10px;
  margin-bottom: 2rem;
}

.consequence h4 {
  color: var(--primary-color);
  margin-bottom: 0.5rem;
  font-size: 1.3rem;
}

.consequence p {
  margin-bottom: 0;
  color: var(--text-color);
}

@media (max-width: 768px) {
  .modal-content {
    padding: 1.5rem;
  }
  
  .character-interaction h2 {
    font-size: 1.8rem;
  }
  
  .interaction-button {
    font-size: 1rem;
  }
}

/* Story Choice Modal Styles */
.story-choice-content {
  max-width: 800px;
  width: 90%;
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.story-choice {
  text-align: center;
}

.story-choice h2 {
  color: var(--primary-color);
  margin-bottom: 0.5rem;
  font-size: 1.8rem;
}

.story-context {
  font-size: 1rem;
  line-height: 1.4;
  margin-bottom: 1rem;
  color: var(--text-color);
}

.choice-options {
  display: flex;
  flex-direction: column;
  gap: 0.8rem;
  max-width: 600px;
  margin: 0 auto;
}

.choice-button {
  background: #2c3e50;
  color: white;
  border: none;
  padding: 1rem 2rem;
  border-radius: 10px;
  font-size: 1.1rem;
  cursor: pointer;
  transition: all 0.3s ease;
  width: 100%;
  text-align: left;
  margin-bottom: 1rem;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}

.choice-button:hover {
  background: #e67e22;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0,0,0,0.2);
}

.choice-button span {
  display: block;
  line-height: 1.4;
}

@media (max-width: 768px) {
  .story-choice-content {
    padding: 1.2rem;
  }
  
  .story-choice h2 {
    font-size: 1.6rem;
    margin-bottom: 0.5rem;
  }
  
  .story-context {
    font-size: 0.95rem;
    margin-bottom: 0.8rem;
  }
  
  .choice-button {
    font-size: 0.95rem;
    padding: 0.7rem 1rem;
  }
}

.banned-books-banner {
  display: flex;
  align-items: center;
  justify-content: flex-start;
  gap: 1.2rem;
  background: linear-gradient(90deg, #ff7043 0%, #ffe0b2 100%);
  color: #fff;
  border-radius: 18px;
  padding: 1.3rem 2.5rem;
  margin: 1.7rem auto 2.5rem auto;
  max-width: 1000px;
  width: 96%;
  font-size: 1.22rem;
  font-weight: 500;
  box-shadow: 0 6px 24px rgba(255, 112, 67, 0.13);
  border-left: 8px solid #d84315;
}

.banned-banner-icon {
  font-size: 2.2rem;
  flex-shrink: 0;
  filter: drop-shadow(0 2px 4px rgba(216,67,21,0.12));
}

.banned-banner-text {
  color: #4e2600;
  letter-spacing: 0.01em;
}

.banned-info-section {
  background: linear-gradient(120deg, #fffbe6 60%, #ffe0b2 100%);
  padding: 4rem 2rem 6rem 2rem;
  text-align: center;
  width: 100%;
  margin: 0;
  border-top: 4px solid #e67e22;
}

.banned-info-section h2 {
  font-size: 2.3rem;
  color: #e67e22;
  margin-bottom: 2.2rem;
  letter-spacing: 0.01em;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.7rem;
}

.banned-info-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 2rem;
  max-width: 1100px;
  margin: 0 auto 2.2rem auto;
  padding: 0 1rem;
}

.banned-info-card {
  background: #fff;
  border-radius: 18px;
  box-shadow: 0 4px 16px rgba(230,126,34,0.13);
  padding: 2.1rem 1.2rem 1.5rem 1.2rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: flex-start;
  gap: 0.7rem;
  border: 2.5px solid #ffe0b2;
  transition: transform 0.22s, box-shadow 0.22s;
}

.banned-info-card:hover {
  transform: translateY(-5px) scale(1.03);
  box-shadow: 0 8px 32px rgba(230,126,34,0.18);
  border-color: #e67e22;
}

.banned-info-emoji {
  font-size: 2.5rem;
  margin-bottom: 0.5rem;
  filter: drop-shadow(0 2px 4px #ffe0b2);
}

.banned-info-card h3 {
  font-size: 1.25rem;
  color: #e67e22;
  margin-bottom: 0.5rem;
  font-weight: 700;
}

.banned-info-card p {
  font-size: 1.05rem;
  color: #444;
  line-height: 1.5;
  margin: 0;
}

.banned-info-footer {
  margin-top: 2.2rem;
  font-size: 1.08rem;
  color: #e67e22;
  background: #fffbe6;
  border-radius: 12px;
  padding: 1.1rem 1.5rem;
  display: inline-block;
  box-shadow: 0 2px 8px rgba(230,126,34,0.13);
}

.copyright-footer {
  width: 100vw;
  background: #f8f8f8;
  color: #bbb;
  text-align: center;
  font-size: 0.72rem;
  padding: 0.18rem 0 0.32rem 0;
  position: fixed;
  left: 0;
  bottom: 0;
  z-index: 1000;
  letter-spacing: 0.01em;
  user-select: none;
  box-shadow: 0 -1px 6px rgba(0,0,0,0.03);
}

.copyright-footer small {
  display: inline-block;
  max-width: 98vw;
  line-height: 1.3;
  opacity: 0.95;
  pointer-events: none;
}

@media (max-width: 600px) {
  .copyright-footer {
    font-size: 0.62rem;
    padding: 0.12rem 0 0.22rem 0;
  }
}
</style>

