<template>
  <div class="story-choice">
    <div v-if="!externalTrigger && !showModal" class="story-choice-button" @click="showInstructions">
      <span class="emoji">🎭</span>
      <h3>Entscheide dich</h3>
    </div>

    <div v-if="showModal" class="modal" @click.self="closeModal">
      <div class="modal-content">
        <button class="close-button" @click="closeModal">×</button>
        <div class="story-container">
          <div v-if="!gameOver" class="story-text">
            <h3>{{ stories[currentIndex].title }}</h3>
            <p>{{ stories[currentIndex].text }}</p>
            <div class="choices">
              <button 
                v-for="(choice, index) in stories[currentIndex].choices" 
                :key="index"
                class="choice-button"
                @click="makeChoice(choice.nextStory)"
              >
                <span>{{ choice.text }}</span>
              </button>
            </div>
          </div>
          <div v-else class="game-over">
            <h3>{{ currentEnding.title }}</h3>
            <p>{{ currentEnding.text }}</p>
            <button class="restart-button" @click="restartGame">Neu starten</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'StoryChoice',
  data() {
    return {
      showModal: false,
      currentIndex: 0,
      gameOver: false,
      currentEnding: null,
      stories: [
        {
          title: "Die erste Entscheidung",
          text: "Du siehst, wie ein Polizist Khalil anhält. Was tust du?",
          choices: [
            {
              text: "Ich bleibe im Auto und beobachte die Situation",
              nextStory: 1
            },
            {
              text: "Ich steige aus und versuche zu helfen",
              nextStory: 2
            },
            {
              text: "Ich rufe sofort um Hilfe",
              nextStory: 3
            }
          ]
        },
        {
          title: "Beobachter",
          text: "Du bleibst im Auto und filmst die Situation mit deinem Handy. Der Polizist wird aggressiv. Was machst du?",
          choices: [
            {
              text: "Ich poste das Video sofort in den sozialen Medien",
              nextStory: 4
            },
            {
              text: "Ich behalte das Video als Beweis",
              nextStory: 5
            }
          ]
        },
        {
          title: "Direkte Konfrontation",
          text: "Du steigst aus und versuchst zu vermitteln. Der Polizist wird nervös. Was tust du?",
          choices: [
            {
              text: "Ich bleibe ruhig und erkläre die Situation",
              nextStory: 6
            },
            {
              text: "Ich werde laut und fordere Gerechtigkeit",
              nextStory: 7
            }
          ]
        },
        {
          title: "Hilfe holen",
          text: "Du rufst um Hilfe. Einige Nachbarn kommen. Was passiert als nächstes?",
          choices: [
            {
              text: "Die Nachbarn bilden einen Schutzring",
              nextStory: 8
            },
            {
              text: "Die Situation eskaliert",
              nextStory: 9
            }
          ]
        },
        {
          title: "Die Wahrheit verbreiten",
          text: "Du hast das Video gepostet. Wie gehst du mit der Aufmerksamkeit um?",
          choices: [
            { text: "Ich gebe Interviews und erzähle meine Sicht", nextStory: 10 },
            { text: "Ich ziehe mich zurück und lasse andere sprechen", nextStory: 11 }
          ]
        },
        {
          title: "Beweis sichern",
          text: "Du behältst das Video als Beweis. Was machst du als Nächstes?",
          choices: [
            { text: "Ich übergebe das Video an die Polizei", nextStory: 12 },
            { text: "Ich zeige das Video der Presse", nextStory: 13 }
          ]
        },
        {
          title: "Deeskalation",
          text: "Du bleibst ruhig und erklärst die Situation. Wie reagiert der Polizist?",
          choices: [
            { text: "Er beruhigt sich und lässt euch gehen", nextStory: 14 },
            { text: "Er bleibt misstrauisch und durchsucht das Auto", nextStory: 15 }
          ]
        },
        {
          title: "Lauter Protest",
          text: "Du wirst laut und forderst Gerechtigkeit. Was passiert?",
          choices: [
            { text: "Weitere Menschen schließen sich an", nextStory: 16 },
            { text: "Die Polizei nimmt dich fest", nextStory: 17 }
          ]
        },
        {
          title: "Schutzring",
          text: "Die Nachbarn bilden einen Schutzring. Wie reagiert die Polizei?",
          choices: [
            { text: "Die Polizei zieht sich zurück", nextStory: 18 },
            { text: "Die Situation bleibt angespannt", nextStory: 19 }
          ]
        },
        {
          title: "Eskalation",
          text: "Die Situation eskaliert. Was tust du?",
          choices: [
            { text: "Ich versuche zu vermitteln", nextStory: 20 },
            { text: "Ich filme alles für Beweise", nextStory: 21 }
          ]
        }
      ],
      endings: [
        {
          title: "Die Stimme der Wahrheit",
          text: "Dein Video wird viral und bringt die Wahrheit ans Licht. Khalil erhält Gerechtigkeit. Lies 'The Hate U Give', um zu erfahren, wie die Geschichte wirklich endet."
        },
        {
          title: "Stiller Zeuge",
          text: "Dein Video wird zum entscheidenden Beweis im Gerichtsverfahren. Erfahre in 'The Hate U Give', wie die wahre Geschichte weitergeht."
        },
        {
          title: "Vermittler",
          text: "Deine ruhige Art hilft, die Situation zu deeskalieren. Khalil kommt mit einer Verwarnung davon. Das Buch 'The Hate U Give' erzählt die wahre Geschichte."
        },
        {
          title: "Kämpfer für Gerechtigkeit",
          text: "Deine Entschlossenheit inspiriert andere, für ihre Rechte einzustehen. Die wahre Geschichte findest du in 'The Hate U Give'."
        },
        {
          title: "Community-Stärke",
          text: "Die Nachbarschaft zeigt Solidarität und schützt Khalil vor weiterer Polizeigewalt. Lies 'The Hate U Give' für die wahre Geschichte."
        },
        {
          title: "Eskalation",
          text: "Die Situation wird außer Kontrolle. Es gibt Verletzte, aber die Community rückt enger zusammen. Erfahre in 'The Hate U Give', was wirklich passiert."
        },
        {
          title: "Die Stimme wird unterdrückt",
          text: "Dein Handy wird vom Polizisten beschlagnahmt. Die Wahrheit bleibt verborgen – doch du gibst nicht auf und suchst andere Wege, dich zu engagieren."
        },
        {
          title: "Falsche Verdächtigung",
          text: "Du wirst selbst von der Polizei befragt und gerätst unter Verdacht. Doch deine Freunde stehen zu dir und helfen, die Wahrheit ans Licht zu bringen."
        },
        {
          title: "Medienrummel",
          text: "Die Medien stürzen sich auf den Fall. Es gibt hitzige Debatten, aber auch viel Unterstützung für Khalil und dich."
        },
        {
          title: "Freundschaft siegt",
          text: "Durch deine Unterstützung bleibt Khalil stark. Eure Freundschaft wächst und ihr setzt euch gemeinsam für Gerechtigkeit ein."
        },
        {
          title: "Familienzusammenhalt",
          text: "Deine Familie unterstützt dich in dieser schwierigen Zeit. Gemeinsam findet ihr Wege, mit der Situation umzugehen."
        },
        {
          title: "Friedlicher Protest",
          text: "Du organisierst mit anderen einen friedlichen Protest. Viele schließen sich an und eure Stimmen werden gehört."
        },
        {
          title: "Neue Hoffnung",
          text: "Trotz Rückschlägen gibst du nicht auf. Deine Beharrlichkeit inspiriert andere und bringt neue Hoffnung in die Community."
        },
        {
          title: "Unbequeme Wahrheit",
          text: "Nicht alle wollen die Wahrheit hören, aber du bleibst standhaft und setzt dich weiter für Gerechtigkeit ein."
        },
        {
          title: "Veränderung beginnt",
          text: "Dein Engagement führt zu kleinen, aber wichtigen Veränderungen in deiner Stadt. Du bist ein Vorbild für andere geworden."
        },
        {
          title: "Solidarität der Nachbarn",
          text: "Die Nachbarschaft hält zusammen und unterstützt Khalils Familie. Gemeinsam seid ihr stark."
        },
        {
          title: "Ein langer Weg",
          text: "Der Kampf für Gerechtigkeit ist nicht leicht, aber du gehst ihn mutig weiter."
        },
        {
          title: "Mut zur Wahrheit",
          text: "Du entscheidest dich, vor Gericht auszusagen. Es ist schwer, aber du weißt, dass es richtig ist."
        },
        {
          title: "Neue Verbündete",
          text: "Du findest neue Freunde, die sich ebenfalls für Gerechtigkeit einsetzen. Gemeinsam seid ihr stärker."
        },
        {
          title: "Die Macht der Worte",
          text: "Dein Erfahrungsbericht wird veröffentlicht und berührt viele Menschen. Deine Geschichte macht Mut."
        },
        {
          title: "Kunst als Protest",
          text: "Du verarbeitest das Erlebte in einem Song oder Bild. Deine Kunst inspiriert andere zum Nachdenken."
        },
        { title: "Mutige Stimme", text: "Du hast deine Stimme genutzt und viele inspiriert. Lies 'The Hate U Give', um zu erfahren, wie es weitergeht!" },
        { title: "Rückzug", text: "Du hast dich zurückgezogen, aber andere kämpfen weiter. Die Geschichte geht im Buch weiter!" },
        { title: "Gerechtigkeit gesucht", text: "Du hast Beweise gesichert, aber der Weg zur Gerechtigkeit ist lang. Erfahre mehr im Buch!" },
        { title: "Öffentliche Aufmerksamkeit", text: "Die Presse berichtet, doch nicht alle glauben dir. Wie es ausgeht, liest du im Buch!" },
        { title: "Freiheit", text: "Ihr dürft gehen, aber die Erfahrung bleibt. Was das für Starr bedeutet, erfährst du im Buch!" },
        { title: "Misstrauen", text: "Die Polizei bleibt misstrauisch. Wie Starr damit umgeht, steht im Buch!" },
        { title: "Gemeinsam stark", text: "Viele schließen sich deinem Protest an. Zusammen seid ihr stark! Lies weiter im Buch." },
        { title: "Festnahme", text: "Du wirst festgenommen, aber deine Stimme bleibt wichtig. Wie es weitergeht, steht im Buch!" },
        { title: "Rückzug der Polizei", text: "Die Polizei zieht sich zurück. Die Community bleibt wachsam. Mehr dazu im Buch!" },
        { title: "Anspannung bleibt", text: "Die Lage bleibt angespannt. Was das für die Beteiligten bedeutet, erfährst du im Buch!" },
        { title: "Vermittlung", text: "Du versuchst zu vermitteln und bringst etwas Ruhe in die Situation. Lies, wie es weitergeht!" },
        { title: "Alles dokumentiert", text: "Du hast alles dokumentiert. Ob das hilft? Die Antwort gibt das Buch!" }
      ]
    }
  },
  computed: {
    currentStory() {
      return this.stories[this.currentIndex]
    }
  },
  methods: {
    showInstructions() {
      this.showModal = true;
      this.currentIndex = 0;
      this.gameOver = false;
    },
    closeModal() {
      this.showModal = false;
    },
    makeChoice(nextStory) {
      if (nextStory >= this.stories.length) {
        this.gameOver = true;
        this.currentEnding = this.endings[nextStory - this.stories.length];
      } else {
        this.currentIndex = nextStory;
      }
    },
    restartGame() {
      this.currentIndex = 0;
      this.gameOver = false;
      this.currentEnding = null;
    }
  },
  props: {
    externalTrigger: {
      type: Boolean,
      default: false
    }
  }
}
</script>

<style scoped>
.story-choice {
  width: 100%;
  height: 100%;
}

.story-choice-button {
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
  position: relative;
  overflow: hidden;
}

.story-choice-button::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(45deg, var(--primary-color), var(--secondary-color));
  opacity: 0;
  transition: opacity 0.3s ease;
}

.story-choice-button:hover::before {
  opacity: 0.1;
}

.story-choice-button:hover {
  transform: translateY(-5px);
  box-shadow: 0 6px 20px rgba(0,0,0,0.15);
}

.emoji {
  font-size: 3rem;
  position: relative;
  z-index: 1;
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
  padding: 2rem;
  border-radius: 20px;
  max-width: 600px;
  width: 90%;
  max-height: 80vh;
  overflow-y: auto;
  position: relative;
  box-shadow: 0 0 30px rgba(0,0,0,0.2);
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

.story-container {
  margin-top: 1rem;
  padding: 1.5rem;
  background: var(--light-color);
  border-radius: 15px;
  box-shadow: inset 0 0 10px rgba(0,0,0,0.1);
}

.story-text {
  margin-bottom: 1rem;
}

.story-text h3 {
  color: var(--primary-color);
  margin-bottom: 1rem;
  font-size: 1.8rem;
  text-align: center;
}

.story-text p {
  line-height: 1.6;
  font-size: 1.1rem;
  color: var(--text-color);
  margin-bottom: 1.5rem;
}

.choices {
  display: flex;
  flex-direction: column;
  gap: 0.8rem;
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

.game-over {
  text-align: center;
  padding: 2rem;
  background: var(--light-color);
  border-radius: 15px;
  margin-top: 2rem;
}

.game-over h3 {
  color: var(--primary-color);
  margin-bottom: 1rem;
  font-size: 2rem;
}

.game-over p {
  line-height: 1.8;
  margin-bottom: 1rem;
}

.restart-button {
  background: var(--primary-color);
  color: white;
  border: none;
  padding: 1rem 2rem;
  border-radius: 10px;
  cursor: pointer;
  margin-top: 2rem;
  transition: all 0.3s ease;
  font-size: 1.1rem;
}

.restart-button:hover {
  background: var(--dark-color);
  transform: translateY(-3px);
  box-shadow: 0 4px 15px rgba(0,0,0,0.2);
}

@media (max-width: 768px) {
  .modal-content {
    width: 95%;
    padding: 1.5rem;
  }
  
  .emoji {
    font-size: 2.5rem;
  }
  
  .story-text h3 {
    font-size: 1.5rem;
  }
  
  .story-text p {
    font-size: 1rem;
  }
}
</style> 