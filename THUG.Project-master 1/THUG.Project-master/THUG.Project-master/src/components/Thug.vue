<template>
  <div class="thug-wrapper">
    <div class="scroll-progress" :style="{ width: scrollPercent + '%' }"></div>

    <div class="hero-section">
      <div class="hero-book-cover">
        <div class="book-spine-accent"></div>
        <div class="author-name">ANGIE THOMAS</div>
        <div class="character-illustration"></div>
        <div class="title-icons">
          <span class="fist-icon">✊</span>
          <span class="coffee-icon">☕</span>
        </div>
        <div class="book-title">THE<br>HATE<br>U<br>GIVE</div>
        <div class="legs-illustration"></div>
        <div class="award-badge"><span>Deutscher<br>Jugendliteratur<br>Preis</span></div>
        <div class="quote-text">»Umwerfend und brillant, ein Klassiker!«<br>Bestsellerautor John Green</div>
      </div>

      <div class="scroll-indicator" @click="scrollToMain">
        <div class="scroll-text">Scroll für mehr</div>
        <div class="scroll-arrow">↓</div>
      </div>
    </div>

    <div class="main-section">
      <div class="book-interface" :class="{ revealed: revealed }" ref="mainInterface">
        <div class="book-cover-section">
          <div class="book-cover">
            <div class="book-spine-accent"></div>
            <div class="author-name">ANGIE THOMAS</div>
            <div class="character-illustration"></div>
            <div class="title-icons">
              <span class="fist-icon">✊</span>
              <span class="coffee-icon">☕</span>
            </div>
            <div class="book-title">THE<br>HATE<br>U<br>GIVE</div>
            <div class="legs-illustration"></div>
            <div class="award-badge"><span>Deutscher<br>Jugendliteratur<br>Preis</span></div>
            <div class="quote-text">»Umwerfend und brillant, ein Klassiker!«<br>Bestsellerautor John Green</div>
          </div>
        </div>

        <div class="content-section">
          <div class="audio-player">
            <button class="control-button" @click="skipBackward"><span>⏮</span></button>
            <button class="play-button" @click="togglePlay"><span>{{ isPlaying ? '⏸' : '▶' }}</span></button>
            <button class="control-button" @click="skipForward"><span>⏭</span></button>
            <div class="audio-controls">
              <span class="time-left">{{ formattedCurrentTime }}</span>
              <div class="progress-container" @click="setProgress">
                <div class="progress-bar">
                  <div class="progress-fill" :style="{ width: progressWidth }"></div>
                </div>
              </div>
              <span class="time-right">{{ formattedDuration }}</span>
            </div>
            <div class="waveform"></div>
          </div>

          <audio ref="audioEl" preload="metadata">
            <source :src="audioSrc" type="audio/mpeg" />
            Ihr Browser unterstützt das Audio-Element nicht.
          </audio>

          <div class="content-placeholder">
            <div class="lyrics-display">
              <div class="lyrics-text">
                <p v-for="(line, i) in currentLyrics" :key="i" class="lyrics-line" :class="{ active: currentLyricIndex === i }">{{ line.text }}</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { onMounted, onBeforeUnmount, ref, reactive, computed } from 'vue'

export default {
  name: 'Thug',
  setup() {
    const audioEl = ref(null)
    const mainInterface = ref(null)
    const isPlaying = ref(false)
    const duration = ref(0)
    const currentTime = ref(0)
    const scrollPercent = ref(0)
    const revealed = ref(false)

    // Vollständige Lyrikliste (eine Spur)
    const fullLyrics = [
      { time: 0, text: 'Heute erzähle ich dir über das Buch The Hate U Give' },
      { time: 3, text: 'worum es geht, wer darin vorkommt' },
      { time: 6, text: 'und warum es so vielen Menschen wichtig ist.' },
      { time: 9, text: 'Vielleicht hast du davon schon gehört.' },
      { time: 11, text: 'Falls nicht: Es lohnt sich wirklich, hinzuhören.' },
      { time: 13, text: 'Die Hauptfigur heißt Starr. Sie ist 16 Jahre alt' },
      { time: 17, text: 'und lebt in einem Viertel, in dem viele Schwarze Menschen wohnen.' },
      { time: 20, text: 'Gleichzeitig geht sie auf eine teure Privatschule,' },
      { time: 25, text: 'wo fast nur weiße Schüler:innen sind.' },
      { time: 27, text: 'Das bedeutet: Sie bewegt sich jeden Tag zwischen zwei Welten' },
      { time: 30, text: 'und muss ständig überlegen, wie sie sich verhalten soll,' },
      { time: 32, text: 'damit sie "reinpasst".' },
      { time: 34, text: 'Ihr Leben verändert sich dramatisch,' },
      { time: 37, text: 'als sie mit ansehen muss, wie ihr Kindheitsfreund Khalil' },
      { time: 39, text: 'bei einer Polizeikontrolle erschossen wird.' },
      { time: 43, text: 'Er war unbewaffnet. Er hat nichts Bedrohliches getan.' },
      { time: 46, text: 'Doch trotzdem wurde geschossen. Und Starr war dabei.' },
      { time: 50, text: 'Danach überschlagen sich die Ereignisse.' },
      { time: 53, text: 'In den Medien wird Khalil als Krimineller dargestellt.' },
      { time: 56, text: 'Die Polizei stellt keine kritischen Fragen.' },
      { time: 59, text: 'Viele Leute glauben nicht, was wirklich passiert ist.' },
      { time: 62, text: 'Aber Starr hat die Wahrheit gesehen.' },
      { time: 65, text: 'Jetzt muss sie entscheiden:' },
      { time: 68, text: 'Soll sie schweigen, um sich und ihre Familie zu schützen?' },
      { time: 71, text: 'Oder soll sie aufstehen und sagen, was wirklich geschehen ist' },
      { time: 74, text: 'auch wenn das gefährlich werden kann?' },
      { time: 77, text: 'In der Geschichte begleiten wir Starr auf ihrem Weg:' },
      { time: 80, text: 'Ihr innerer Kampf, ihre Angst, ihr Mut.' },
      { time: 83, text: 'Wir sehen, wie sie sich verändert' },
      { time: 86, text: 'und wie stark ihre Stimme wird.' },
      { time: 89, text: 'Es gibt viele starke Nebenfiguren:' },
      { time: 92, text: 'Ihren Vater Maverick, der früher in einer Gang war' },
      { time: 95, text: 'und heute alles für seine Familie tut.' },
      { time: 98, text: 'Ihre Mutter Lisa, die ihr Sicherheit gibt.' },
      { time: 100, text: 'Oder ihre Freunde, bei denen sie lernt,' },
      { time: 102, text: 'wer wirklich hinter ihr steht – und wer nicht.' },
      { time: 105, text: 'Das Buch zeigt nicht nur Starrs persönliche Geschichte.' },
      { time: 108, text: 'Es geht auch um große Themen:' },
      { time: 111, text: 'Rassismus, Polizeigewalt, Protest, Vorurteile und Ungleichheit.' },
      { time: 114, text: 'Es zeigt, wie tief manche Probleme in unserer Gesellschaft stecken' },
      { time: 117, text: 'und wie schwer es ist, etwas daran zu ändern.' },
      { time: 120, text: 'Aber genau das macht das Buch so stark.' },
      { time: 123, text: 'Es erzählt von echter Wut, echter Angst, echter Hoffnung.' },
      { time: 126, text: 'Von jungen Menschen, die sich nicht mehr alles gefallen lassen.' },
      { time: 129, text: 'Und von der Kraft, die entsteht,' },
      { time: 132, text: 'wenn man den Mut hat, die eigene Stimme zu erheben.' },
      { time: 134, text: 'Was verpasst man, wenn man dieses Buch nicht liest?' },
      { time: 137, text: 'Man verpasst die Chance, sich in jemanden hineinzuversetzen,' },
      { time: 140, text: 'der ganz andere Erfahrungen macht als man selbst.' },
      { time: 144, text: 'Man verpasst Gefühle, Gedanken, Erlebnisse,' },
      { time: 146, text: 'die in keinem Schulbuch stehen.' },
      { time: 149, text: 'Und man verpasst vielleicht den Moment,' },
      { time: 152, text: 'in dem man denkt: "Das macht was mit mir.' },
      { time: 155, text: 'Ich verstehe jetzt mehr."' },
      { time: 158, text: 'Deshalb ist es so schlimm, wenn The Hate U Give verboten wird.' },
      { time: 161, text: 'Denn Bücher wie dieses machen uns nicht dümmer – sondern mutiger.' },
      { time: 164, text: 'Sie zeigen uns, wie wichtig es ist, Fragen zu stellen.' },
      { time: 167, text: 'Und nicht einfach nur zu schweigen.' }
    ]

    const tracks = reactive([
      { label: 'Teil 1', src: new URL('./THUG/THUG.mp3', import.meta.url).href, lyrics: fullLyrics }
    ])

    const currentTrackIndex = ref(0)
    const currentTrack = computed(() => tracks[currentTrackIndex.value])
    const audioSrc = computed(() => currentTrack.value.src)
    const currentLyrics = computed(() => currentTrack.value.lyrics)

    const currentLyricIndex = ref(-1)

    const formattedCurrentTime = computed(() => formatTime(currentTime.value))
    const formattedDuration = computed(() => formatTime(duration.value))
    const progressWidth = computed(() => {
      if (!duration.value) return '0%'
      return `${(currentTime.value / duration.value) * 100}%`
    })

    function formatTime(time) {
      const min = Math.floor(time / 60)
      const sec = Math.floor(time % 60).toString().padStart(2, '0')
      return `${min}:${sec}`
    }

    function togglePlay() {
      if (!audioEl.value) return
      if (audioEl.value.paused) {
        audioEl.value.play()
        isPlaying.value = true
      } else {
        audioEl.value.pause()
        isPlaying.value = false
      }
    }

    function skipBackward() {
      if (!audioEl.value) return
      audioEl.value.currentTime = Math.max(0, audioEl.value.currentTime - 10)
    }
    function skipForward() {
      if (!audioEl.value) return
      audioEl.value.currentTime = Math.min(audioEl.value.duration || 0, audioEl.value.currentTime + 10)
    }
    function setProgress(e) {
      if (!audioEl.value) return
      const rect = e.currentTarget.getBoundingClientRect()
      const percent = (e.clientX - rect.left) / rect.width
      audioEl.value.currentTime = percent * (audioEl.value.duration || 0)
    }

    function updateScrollProgress() {
      const top = window.pageYOffset
      const doc = document.body.scrollHeight - window.innerHeight
      scrollPercent.value = doc > 0 ? (top / doc) * 100 : 0
    }

    function scrollToMain() {
      if (mainInterface.value) {
        mainInterface.value.scrollIntoView({ behavior: 'smooth', block: 'center' })
      }
    }

    function computeCurrentLyricIndex() {
      const t = audioEl.value ? audioEl.value.currentTime : 0
      let idx = -1
      const arr = currentLyrics.value
      for (let i = 0; i < arr.length; i++) {
        const start = Number(arr[i].time) || 0
        const nextStart = i < arr.length - 1 ? Number(arr[i + 1].time) || (start + 4) : start + 4
        const minDur = arr[i].text.length < 60 ? 2 : 4
        const end = Math.max(start + minDur, nextStart)
        if (t >= start && t < end) { idx = i; break }
      }
      if (idx !== currentLyricIndex.value) {
        currentLyricIndex.value = idx
        if (idx !== -1) {
          requestAnimationFrame(() => {
            const container = document.querySelector('.lyrics-display')
            const active = container && container.querySelector('.lyrics-line.active')
            if (active && active.scrollIntoView) {
              active.scrollIntoView({ behavior: 'auto', block: 'center' })
            }
          })
        }
      }
    }

    onMounted(() => {
      updateScrollProgress()
      window.addEventListener('scroll', updateScrollProgress)

      if (audioEl.value) {
        audioEl.value.addEventListener('loadedmetadata', () => {
          duration.value = audioEl.value?.duration || 0
        })
        audioEl.value.addEventListener('timeupdate', () => {
          currentTime.value = audioEl.value?.currentTime || 0
          computeCurrentLyricIndex()
        })
        audioEl.value.addEventListener('ended', () => {
          isPlaying.value = false
        })
      }

      if (mainInterface.value && 'IntersectionObserver' in window) {
        const observer = new IntersectionObserver((entries) => {
          entries.forEach(entry => { if (entry.isIntersecting) revealed.value = true })
        }, { threshold: 0.2, rootMargin: '0px 0px -100px 0px' })
        observer.observe(mainInterface.value)
      } else {
        revealed.value = true
      }
    })

    onBeforeUnmount(() => {
      window.removeEventListener('scroll', updateScrollProgress)
    })

    return {
      audioEl,
      mainInterface,
      isPlaying,
      duration,
      currentTime,
      scrollPercent,
      revealed,
      tracks,
      currentTrackIndex,
      currentTrack,
      audioSrc,
      currentLyrics,
      currentLyricIndex,
      formattedCurrentTime,
      formattedDuration,
      progressWidth,
      togglePlay,
      skipBackward,
      skipForward,
      setProgress,
      scrollToMain
    }
  }
}
</script>

<style scoped>
* { box-sizing: border-box; }
.thug-wrapper { font-family: 'Inter', sans-serif; background: transparent; max-width: 100%; overflow-x: hidden; }

/* Compact: kein Scrollen im Modal → Hero ausblenden */
.hero-section { display: none; }
.hero-book-cover {
  width: 380px; height: 520px; border-radius: 16px; padding: 35px 30px; text-align: center;
  background: linear-gradient(135deg, #fafafa 0%, #f0f0f0 100%);
  box-shadow: 0 30px 70px rgba(0,0,0,0.4), 0 10px 30px rgba(0,0,0,0.2), inset 0 1px 0 rgba(255,255,255,0.9);
  transform: perspective(1000px) rotateY(-12deg) rotateX(4deg);
  animation: bookFloatIn 1.5s cubic-bezier(0.4,0,0.2,1) forwards, bookFloat 6s ease-in-out 2s infinite;
  opacity: 0; position: relative; display: flex; flex-direction: column; align-items: center;
}
@keyframes bookFloatIn {
  0% { opacity: 0; transform: perspective(1000px) rotateY(-35deg) rotateX(15deg) translateY(120px) scale(0.7); }
  100% { opacity: 1; transform: perspective(1000px) rotateY(-12deg) rotateX(4deg) translateY(0) scale(1); }
}
@keyframes bookFloat {
  0%,100% { transform: perspective(1000px) rotateY(-12deg) rotateX(4deg) translateY(0) scale(1); }
  25% { transform: perspective(1000px) rotateY(-8deg) rotateX(2deg) translateY(-20px) scale(1.02); }
  50% { transform: perspective(1000px) rotateY(-16deg) rotateX(6deg) translateY(-12px) scale(1.01); }
  75% { transform: perspective(1000px) rotateY(-10deg) rotateX(3deg) translateY(-25px) scale(1.03); }
}
.scroll-indicator { position: absolute; bottom: 40px; left: 50%; transform: translateX(-50%); color: #fff; text-align: center; cursor: pointer; }
.scroll-text { font-size: 18px; margin-bottom: 12px; letter-spacing: 1.5px; font-weight: 300; }
.scroll-arrow { font-size: 28px; animation: bounce 2s infinite; }
@keyframes bounce { 0%,20%,50%,80%,100%{transform:translateY(0)} 40%{transform:translateY(-12px)} 60%{transform:translateY(-6px)} }

.main-section { min-height: auto; display: flex; justify-content: center; align-items: center; padding: 8px; width: 100%; overflow: hidden; }
.book-interface { background: #ffffff; border-radius: 14px; padding: 10px; width: 100%; max-width: 100%; display: grid; grid-template-columns: 190px 1fr; gap: 10px; border: 0; box-shadow: none; overflow: hidden; }
.book-interface.revealed { opacity: 1; }
.book-cover-section { display: flex; justify-content: center; align-items: center; }
.book-cover { width: 190px; height: 250px; background: #fff; border: 1px solid #eee; border-radius: 10px; position: relative; padding: 10px 10px 26px 10px; text-align: center; }
.author-name { font-size: 11px; color: #B91C1C; font-weight: 700; letter-spacing: 2px; text-transform: uppercase; margin-bottom: 8px; }
.book-title { font-size: 16px; font-weight: 900; color: #000; line-height: 1.08; margin: 8px 0 10px 0; font-family: 'Playfair Display', serif; text-transform: uppercase; letter-spacing: 0.4px; word-break: break-word; }
.title-icons { display: flex; justify-content: space-between; width: 100%; margin: 8px 0; }
.fist-icon, .coffee-icon { font-size: 20px; filter: drop-shadow(0 1px 2px rgba(0,0,0,0.2)); }
.award-badge { position: absolute; bottom: 42px; left: 10px; width: 52px; height: 52px; background: radial-gradient(circle at 30% 30%, #e8c85a, #b8860b); border-radius: 50%; display: flex; align-items: center; justify-content: center; padding: 6px; box-sizing: border-box; overflow: hidden; }
.award-badge span { display: block; color: #fff; font-weight: 800; text-align: center; line-height: 1.05; font-size: 7.4px; word-break: break-word; hyphens: auto; letter-spacing: 0.2px; }
.quote-text { position: absolute; bottom: 10px; left: 10px; right: 10px; font-size: 9px; color: #666; text-align: center; font-style: italic; }
.publisher-logo { position: absolute; bottom: 8px; right: 12px; background: #B91C1C; color: white; padding: 4px 8px; border-radius: 6px; font-size: 11px; font-weight: 700; }

.content-section { display: grid; grid-template-rows: auto 1fr; gap: 8px; min-width: 0; }
.audio-player { background: #ffffff; border-radius: 10px; padding: 8px 10px; display: grid; grid-template-columns: auto auto auto 1fr; align-items: center; gap: 8px; border: 1px solid #eee; box-shadow: none; }
.control-button { width: 34px; height: 34px; background: #f2f2f2; color: #3498db; border: 1px solid #e6e6e6; border-radius: 50%; font-size: 18px; cursor: pointer; display: flex; align-items: center; justify-content: center; }
.play-button { width: 48px; height: 48px; background: linear-gradient(135deg, #3498db 0%, #2980b9 100%); color: #fff; border: none; border-radius: 50%; font-size: 20px; cursor: pointer; display: flex; align-items: center; justify-content: center; }
.audio-controls { display: grid; grid-template-columns: 52px 1fr 52px; align-items: center; gap: 10px; width: 100%; }
.time-left, .time-right { font-size: 12px; color: #495057; text-align: center; }
.progress-container { width: 100%; height: 10px; background: #e9ecef; border-radius: 999px; cursor: pointer; position: relative; overflow: hidden; }
.progress-bar { width: 100%; height: 100%; position: relative; }
.progress-fill { height: 100%; background: linear-gradient(90deg, #3498db, #B91C1C); border-radius: 999px; width: 0%; transition: width 0.2s; position: absolute; left: 0; top: 0; }
.waveform { display: none; }

.content-placeholder { background: #ffffff; border-radius: 10px; padding: 10px; display: grid; grid-template-rows: 1fr; gap: 6px; min-height: 0; border: 1px solid #eee; box-shadow: none; }
.lyrics-display { width: 100%; max-height: 150px; overflow: hidden; background: #fafafa; border: 1px solid #f0f0f0; border-radius: 8px; padding: 10px; margin: 0; }
.lyrics-text { font-size: 14px; color: #222; line-height: 1.4; }
.lyrics-line { margin: 0; padding: 1px 0; transition: color 0.03s, background 0.03s, font-size 0.12s, box-shadow 0.12s; }
.lyrics-line.active { color: #fff; background: linear-gradient(90deg, #3498db 0%, #B91C1C 100%); border-radius: 6px; padding: 2px 8px; font-weight: 800; font-size: 16px; }

.book-spine-accent { position: absolute; left: 0; top: 0; width: 8px; height: 100%; background: linear-gradient(180deg, #B91C1C 0%, #991B1B 100%); border-radius: 6px; box-shadow: none; }
.scroll-progress { display: none; }

/* Tablet responsiveness without changing layout semantics */
@media (max-width: 1200px) {
  .book-interface { grid-template-columns: 180px 1fr; }
  .book-cover { width: 180px; height: 240px; }
  .lyrics-display { max-height: 160px; }
}
@media (max-width: 992px) {
  .book-interface { grid-template-columns: 170px 1fr; gap: 8px; }
  .book-cover { width: 170px; height: 230px; }
  .audio-controls { grid-template-columns: 48px 1fr 48px; }
}
@media (max-width: 768px) {
  .book-interface { grid-template-columns: 1fr; }
  .book-cover { width: 160px; height: 220px; margin: 0 auto; }
  .lyrics-display { max-height: 140px; }
}
@media (max-width: 576px) {
  .book-interface { padding: 8px; }
  .audio-player { grid-template-columns: auto auto auto 1fr; gap: 6px; padding: 8px; }
  .audio-controls { grid-template-columns: 44px 1fr 44px; gap: 8px; }
  .progress-container { height: 8px; }
  .book-cover { width: 150px; height: 210px; }
  .award-badge { width: 48px; height: 48px; padding: 5px; }
  .award-badge span { font-size: 7px; }
}
@media (max-width: 420px) {
  .book-cover { width: 140px; height: 200px; }
  .author-name { font-size: 10px; letter-spacing: 1.6px; }
  .book-title { font-size: 15px; }
  .fist-icon, .coffee-icon { font-size: 18px; }
  .award-badge { width: 46px; height: 46px; padding: 4px; }
  .award-badge span { font-size: 6.8px; }
}
</style>
