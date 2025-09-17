<template>
  <div class="timeline-modal" v-if="showModal" @click.self="closeModal">
    <div class="modal-content">
      <button class="close-button" @click="closeModal">&times;</button>
      <h2>Zeitstrahl der Geschichte</h2>
      <p class="game-description">Erlebe die wichtigsten Ereignisse aus "The Hate U Give"</p>
      <div class="timeline-horizontal">
        <div class="timeline-track">
          <div v-for="(event, index) in events" :key="index" class="timeline-node-wrap">
            <div
              class="timeline-node"
              :class="{ active: currentEventIndex >= index, selected: selectedEvent === event }"
              @click="showEventDetails(event, index)"
            >
              <span class="timeline-icon">{{ eventIcons[index] }}</span>
            </div>
            <div class="timeline-label">
              <div class="timeline-title">{{ event.title }}</div>
              <div class="timeline-date">{{ event.date }}</div>
            </div>
            <div v-if="index < events.length - 1" class="timeline-arrow">→</div>
          </div>
        </div>
      </div>
      <transition name="fade">
        <div v-if="selectedEvent" class="timeline-details-below">
          <h3><span class="bubble-icon">{{ eventIcons[selectedIndex] }}</span>{{ selectedEvent.title }}</h3>
          <p class="event-date">{{ selectedEvent.date }}</p>
          <p class="event-description">{{ selectedEvent.description }}</p>
        </div>
      </transition>
    </div>
  </div>
</template>

<script>
export default {
  name: 'TimelineGame',
  data() {
    return {
      showModal: false,
      currentEventIndex: 0,
      selectedEvent: null,
      selectedIndex: null,
      eventIcons: ['🌑', '🌗', '🌕', '⭐', '🚀'],
      events: [
        {
          title: "Ein Abend, der alles verändert",
          date: "Anfang",
          description: "Ein unerwartetes Ereignis bringt Starrs Welt ins Wanken. In einer scheinbar normalen Nacht geschieht etwas, das ihr Leben und das ihrer Freunde für immer verändert. Was ist passiert? Finde es heraus!",
        },
        {
          title: "Zwei Welten, eine Stimme",
          date: "Mitte",
          description: "Starr steht zwischen zwei Welten und muss lernen, ihre eigene Stimme zu finden. Sie spürt den Druck von beiden Seiten und fragt sich, wie sie sich entscheiden soll. Wie entscheidet sie sich?",
        },
        {
          title: "Mut, Freundschaft und Hoffnung",
          date: "Wendepunkt",
          description: "Gemeinsam mit Freunden und Familie wächst Starr über sich hinaus. Sie entdeckt, was es heißt, für andere einzustehen und Hoffnung zu geben. Was gibt ihr Kraft?",
        },
        {
          title: "Ein Buch, das bewegt",
          date: "Ende?",
          description: "Wie geht es weiter? Entdecke die ganze Geschichte in 'The Hate U Give' und lass dich von Starrs Weg inspirieren!",
        },
        {
          title: "Deine eigene Stimme zählt!",
          date: "Ausblick",
          description: "Jede Entscheidung, die du triffst, kann etwas bewegen. Was würdest du tun? Lass dich von Starrs Mut anstecken und finde deine eigene Stimme!",
        }
      ]
    }
  },
  methods: {
    showTimeline() {
      this.showModal = true
      this.selectedEvent = null
      this.selectedIndex = null
    },
    closeModal() {
      this.showModal = false
      this.selectedEvent = null
      this.selectedIndex = null
    },
    showEventDetails(event, index) {
      if (this.selectedEvent === event) {
        this.selectedEvent = null;
        this.selectedIndex = null;
      } else {
        this.selectedEvent = event;
        this.selectedIndex = index;
      }
    }
  }
}
</script>

<style scoped>
.timeline-modal {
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
  padding: 3.2rem 2.2rem 3.2rem 2.2rem;
  border-radius: 28px;
  max-width: 1100px;
  width: 99vw;
  max-height: 95vh;
  min-height: 650px;
  min-width: 340px;
  overflow: visible;
  position: relative;
  box-shadow: 0 12px 48px rgba(44,62,80,0.18);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: flex-start;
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
  margin-bottom: 2.2rem;
  color: #666;
  font-size: 1.08rem;
}

.timeline-horizontal {
  width: 100%;
  overflow-x: auto;
  padding-bottom: 1.2rem;
  overflow-y: visible;
}
.timeline-track {
  display: flex;
  align-items: flex-end;
  justify-content: center;
  gap: 2.1rem;
  min-width: 600px;
  width: 100%;
  overflow: visible;
}
.timeline-node-wrap {
  display: flex;
  flex-direction: column;
  align-items: center;
  position: static;
  min-width: 90px;
  margin-top: 18px;
}
.timeline-node {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: linear-gradient(135deg, #e67e22 60%, #ffe0b2 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.85rem;
  color: #fff;
  box-shadow: 0 4px 16px rgba(230,126,34,0.13);
  border: 3px solid #fff;
  cursor: pointer;
  transition: box-shadow 0.22s, transform 0.22s, background 0.22s;
  margin-bottom: 0.5rem;
  z-index: 2;
  outline: 0;
  margin-top: 12px;
}
.timeline-node:hover,
.timeline-node:focus {
  background: linear-gradient(135deg, #e67e22 60%, #ffb347 100%);
  box-shadow: 0 0 0 7px #ffe0b2, 0 8px 32px rgba(230,126,34,0.18);
  transform: scale(1.08);
  outline: 0;
}
.timeline-node.selected {
  box-shadow: 0 0 0 0px #fff, 0 0 0 5px #ff9800, 0 0 16px 2px #ff9800;
  transform: scale(1.09);
  background: linear-gradient(135deg, #2c3e50 60%, #e67e22 100%);
  color: #fff;
  border-color: #e67e22;
}
.timeline-label {
  text-align: center;
  margin-top: 0.1rem;
  margin-bottom: 0.1rem;
}
.timeline-title {
  font-size: 1.18rem;
  font-weight: 700;
  color: #2c3e50;
  margin-bottom: 0.08rem;
}
.timeline-date {
  font-size: 1.02rem;
  color: #e67e22;
  font-weight: 500;
}
.timeline-arrow {
  font-size: 1.85rem;
  color: #e67e22;
  margin: 0 0.25rem 0 0.25rem;
  align-self: center;
  user-select: none;
}
.timeline-details-below {
  margin-top: 1.2rem;
  background: linear-gradient(120deg, #fffbe6 60%, #ffe0b2 100%);
  color: #2c3e50;
  border-radius: 18px;
  box-shadow: 0 6px 24px rgba(230,126,34,0.13);
  padding: 0.7rem 1.1rem 0.7rem 1.1rem;
  min-width: 180px;
  max-width: 420px;
  z-index: 10;
  text-align: center;
  border: 2px solid #e67e22;
  display: flex;
  flex-direction: column;
  align-items: center;
  animation: fadeInBubble 0.22s;
}
.timeline-details-below h3 {
  font-size: 1.08rem;
  font-weight: 800;
  margin-bottom: 0.4rem;
  color: #e67e22;
  display: flex;
  align-items: center;
  gap: 0.4rem;
}
.timeline-details-below .bubble-icon {
  font-size: 1.2rem;
  margin-right: 0.15rem;
}
.timeline-details-below .event-date {
  font-size: 0.92rem;
  color: #2c3e50;
  font-weight: 600;
  margin-bottom: 0.3rem;
}
.timeline-details-below .event-description {
  font-size: 0.97rem;
  color: #444;
  margin-bottom: 0.1rem;
  line-height: 1.5;
}
@keyframes fadeInBubble {
  from { opacity: 0; transform: scale(0.97); }
  to   { opacity: 1; transform: scale(1); }
}
@media (max-width: 900px) {
  .modal-content {
    max-width: 99vw;
    padding: 1.2rem 0.5rem 1.2rem 0.5rem;
    min-height: 420px;
  }
  .timeline-track {
    min-width: 320px;
    gap: 0.7rem;
  }
  .timeline-node {
    width: 26px;
    height: 26px;
    font-size: 0.8rem;
  }
  .timeline-details-below {
    min-width: 100px;
    max-width: 99vw;
    padding: 0.4rem 0.3rem;
    font-size: 0.85rem;
  }
}
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.2s;
}
.fade-enter, .fade-leave-to {
  opacity: 0;
}
</style> 