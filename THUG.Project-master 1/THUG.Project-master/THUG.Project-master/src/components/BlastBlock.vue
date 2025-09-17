<template>
  <div class="blast-block-container">
    <div class="scoreboard">
      <span>👑 Punkte: {{ score }}</span>
      <button class="restart-btn" @click="resetGame">Neustart</button>
    </div>
    <div class="description">Einfach nur ein Spiel!</div>
    <div class="block-grid-wrapper">
      <div class="block-grid">
        <div v-for="(row, rowIdx) in grid" :key="rowIdx" class="block-row">
          <div v-for="(cell, colIdx) in row" :key="colIdx" class="block-cell" :class="blockColorClass(cell)"></div>
        </div>
        <div class="block-drag-preview" v-if="dragPreview" :style="dragPreviewStyle">
          <div v-for="(row, r) in dragPreview" :key="r" class="block-row">
            <div v-for="(cell, c) in row" :key="c" class="block-cell" :class="cell ? dragPreviewColor : ''"></div>
          </div>
        </div>
      </div>
    </div>
    <div class="block-choices">
      <div v-for="(block, idx) in blocks" :key="idx" class="block-choice" :class="{ used: block.used || dragging }" @mousedown="!dragging && startDrag(idx, $event)" @touchstart.prevent="!dragging && startDrag(idx, $event)" draggable="false">
        <div v-for="(row, r) in block.shape" :key="r" class="block-row">
          <div v-for="(cell, c) in row" :key="c" class="block-cell" :class="cell ? block.color : ''"></div>
        </div>
      </div>
    </div>
    <div v-if="gameOver" class="game-over">Game Over! <button class="restart-btn" @click="resetGame">Nochmal!</button></div>
  </div>
</template>

<script>
const GRID_SIZE = 7;
const BLOCK_SHAPES = [
  [[1]],
  [[1,1]],
  [[1],[1]],
  [[1,1,1]],
  [[1],[1],[1]],
  [[1,1],[1,1]],
  [[1,0],[1,0],[1,1]],
  [[1,1,1],[0,1,0]],
  [[0,1,1],[1,1,0]],
  [[1,1,1,1]],
  [[1],[1],[1],[1]],
  [[0,1,0],[1,1,1],[0,1,0]]
];
const BLOCK_COLORS = [
  'block-orange',
  'block-blue',
  'block-green',
  'block-red',
  'block-purple',
  'block-yellow',
  'block-cyan',
  'block-pink',
  'block-brown',
  'block-teal',
  'block-lime',
  'block-violet'
];
function randomBlock() {
  const idx = Math.floor(Math.random() * BLOCK_SHAPES.length);
  const shape = BLOCK_SHAPES[idx];
  const color = BLOCK_COLORS[idx % BLOCK_COLORS.length];
  return { shape, color, used: false };
}
export default {
  name: 'BlastBlock',
  data() {
    return {
      grid: Array.from({ length: GRID_SIZE }, () => Array(GRID_SIZE).fill(0)),
      blocks: [randomBlock(), randomBlock(), randomBlock()],
      dragging: false,
      dragBlockIdx: null,
      dragOffset: { x: 0, y: 0 },
      dragPreview: null,
      dragPreviewColor: null,
      dragPreviewPos: { x: 0, y: 0 },
      score: 0,
      gameOver: false
    };
  },
  computed: {
    dragPreviewStyle() {
      if (!this.dragPreview) return {};
      return {
        left: this.dragPreviewPos.x + 'px',
        top: this.dragPreviewPos.y + 'px',
        position: 'absolute',
        pointerEvents: 'none',
        opacity: 0.7,
        zIndex: 10
      };
    }
  },
  methods: {
    blockColorClass(cell) {
      if (typeof cell === 'string' && cell) return cell;
      return '';
    },
    resetGame() {
      this.grid = Array.from({ length: GRID_SIZE }, () => Array(GRID_SIZE).fill(0));
      this.blocks = [randomBlock(), randomBlock(), randomBlock()];
      this.score = 0;
      this.gameOver = false;
      this.dragging = false;
      this.dragBlockIdx = null;
      this.dragPreview = null;
      this.dragPreviewColor = null;
    },
    startDrag(idx, e) {
      if (this.blocks[idx].used || this.gameOver || this.dragging) return;
      this.dragging = true;
      this.dragBlockIdx = idx;
      this.dragPreview = this.blocks[idx].shape;
      this.dragPreviewColor = this.blocks[idx].color;
      this.updateDragPreview(e);
      document.addEventListener('mousemove', this.onDragMove);
      document.addEventListener('mouseup', this.onDragEnd);
      document.addEventListener('touchmove', this.onDragMove, { passive: false });
      document.addEventListener('touchend', this.onDragEnd);
    },
    onDragMove(e) {
      if (!this.dragging) return;
      this.updateDragPreview(e);
    },
    updateDragPreview(e) {
      let x, y;
      if (e.touches && e.touches.length) {
        x = e.touches[0].clientX;
        y = e.touches[0].clientY;
      } else {
        x = e.clientX;
        y = e.clientY;
      }
      const gridRect = this.$el.querySelector('.block-grid').getBoundingClientRect();
      this.dragPreviewPos = {
        x: x - gridRect.left - 20,
        y: y - gridRect.top - 20
      };
    },
    onDragEnd(e) {
      if (!this.dragging) return;
      document.removeEventListener('mousemove', this.onDragMove);
      document.removeEventListener('mouseup', this.onDragEnd);
      document.removeEventListener('touchmove', this.onDragMove);
      document.removeEventListener('touchend', this.onDragEnd);
      // Versuche Block zu platzieren
      const gridRect = this.$el.querySelector('.block-grid').getBoundingClientRect();
      let x, y;
      if (e.changedTouches && e.changedTouches.length) {
        x = e.changedTouches[0].clientX;
        y = e.changedTouches[0].clientY;
      } else {
        x = e.clientX;
        y = e.clientY;
      }
      const col = Math.round((x - gridRect.left - 20) / 40);
      const row = Math.round((y - gridRect.top - 20) / 40);
      if (this.canPlaceBlock(row, col, this.blocks[this.dragBlockIdx].shape)) {
        this.placeBlock(row, col, this.blocks[this.dragBlockIdx].shape, this.blocks[this.dragBlockIdx].color);
        this.blocks[this.dragBlockIdx].used = true;
        this.checkClear();
        this.score += this.countBlockCells(this.blocks[this.dragBlockIdx].shape);
        if (this.blocks.every(b => b.used)) {
          this.blocks = [randomBlock(), randomBlock(), randomBlock()];
        }
        if (!this.canPlaceAnyBlock()) {
          this.gameOver = true;
        }
      }
      this.dragging = false;
      this.dragBlockIdx = null;
      this.dragPreview = null;
      this.dragPreviewColor = null;
    },
    canPlaceBlock(row, col, shape) {
      for (let r = 0; r < shape.length; r++) {
        for (let c = 0; c < shape[0].length; c++) {
          if (shape[r][c]) {
            const gr = row + r;
            const gc = col + c;
            if (gr < 0 || gr >= GRID_SIZE || gc < 0 || gc >= GRID_SIZE) return false;
            if (this.grid[gr][gc]) return false;
          }
        }
      }
      return true;
    },
    placeBlock(row, col, shape, color) {
      for (let r = 0; r < shape.length; r++) {
        for (let c = 0; c < shape[0].length; c++) {
          if (shape[r][c]) {
            this.grid[row + r][col + c] = color;
          }
        }
      }
    },
    checkClear() {
      // Reihen und Spalten löschen
      let cleared = 0;
      // Reihen
      for (let r = 0; r < GRID_SIZE; r++) {
        if (this.grid[r].every(cell => cell)) {
          this.grid[r] = Array(GRID_SIZE).fill(0);
          cleared++;
        }
      }
      // Spalten
      for (let c = 0; c < GRID_SIZE; c++) {
        let full = true;
        for (let r = 0; r < GRID_SIZE; r++) {
          if (!this.grid[r][c]) full = false;
        }
        if (full) {
          for (let r = 0; r < GRID_SIZE; r++) {
            this.grid[r][c] = 0;
          }
          cleared++;
        }
      }
      this.score += cleared * GRID_SIZE;
    },
    countBlockCells(shape) {
      let count = 0;
      for (let r = 0; r < shape.length; r++) {
        for (let c = 0; c < shape[0].length; c++) {
          if (shape[r][c]) count++;
        }
      }
      return count;
    },
    canPlaceAnyBlock() {
      for (const block of this.blocks) {
        if (block.used) continue;
        for (let r = 0; r < GRID_SIZE; r++) {
          for (let c = 0; c < GRID_SIZE; c++) {
            if (this.canPlaceBlock(r, c, block.shape)) return true;
          }
        }
      }
      return false;
    }
  },
  mounted() {
    document.addEventListener('mousemove', this.onDragMove);
    document.addEventListener('mouseup', this.onDragEnd);
    document.addEventListener('touchmove', this.onDragMove, { passive: false });
    document.addEventListener('touchend', this.onDragEnd);
  },
  beforeDestroy() {
    document.removeEventListener('mousemove', this.onDragMove);
    document.removeEventListener('mouseup', this.onDragEnd);
    document.removeEventListener('touchmove', this.onDragMove);
    document.removeEventListener('touchend', this.onDragEnd);
  }
};
</script>

<style scoped>
.blast-block-container {
  width: 480px;
  margin: 0 auto;
  background: #fffbe6;
  border-radius: 18px;
  box-shadow: 0 6px 24px rgba(230,126,34,0.13);
  padding: 1.2rem 1.2rem 2.2rem 1.2rem;
  position: relative;
  text-align: center;
}
.scoreboard {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.7rem;
  font-size: 1.2rem;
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
.description {
  margin-bottom: 1.1rem;
  color: #e67e22;
  font-weight: 600;
}
.block-grid-wrapper {
  width: 320px;
  height: 320px;
  margin: 0 auto 1.2rem auto;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
}
.block-grid {
  width: 280px;
  height: 280px;
  background: #ffe0b2;
  border-radius: 12px;
  display: flex;
  flex-direction: column;
  position: absolute;
  left: 50%;
  top: 50%;
  transform: translate(-50%, -50%);
  box-shadow: 0 2px 8px rgba(230,126,34,0.13);
  z-index: 1;
  transition: none;
}
.block-row {
  display: flex;
}
.block-cell {
  width: 40px;
  height: 40px;
  border: 1px solid #e0c080;
  background: #fff;
  border-radius: 6px;
  margin: 1px;
  box-sizing: border-box;
  transition: background 0.2s;
}
.block-orange { background: #e67e22 !important; border-color: #e67e22 !important; }
.block-blue { background: #3498db !important; border-color: #3498db !important; }
.block-green { background: #27ae60 !important; border-color: #27ae60 !important; }
.block-red { background: #e74c3c !important; border-color: #e74c3c !important; }
.block-purple { background: #8e44ad !important; border-color: #8e44ad !important; }
.block-yellow { background: #f1c40f !important; border-color: #f1c40f !important; }
.block-cyan { background: #1abc9c !important; border-color: #1abc9c !important; }
.block-pink { background: #fd79a8 !important; border-color: #fd79a8 !important; }
.block-brown { background: #a0522d !important; border-color: #a0522d !important; }
.block-teal { background: #00b894 !important; border-color: #00b894 !important; }
.block-lime { background: #b2ff59 !important; border-color: #b2ff59 !important; }
.block-violet { background: #6c5ce7 !important; border-color: #6c5ce7 !important; }
.block-cell.filled {
  background: #e67e22;
  border-color: #e67e22;
  box-shadow: 0 2px 8px rgba(230,126,34,0.13);
}
.block-choices {
  display: flex;
  justify-content: center;
  gap: 1.2rem;
  margin-top: 1.2rem;
}
.block-choice {
  display: inline-block;
  padding: 0.3rem;
  background: #fff;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(230,126,34,0.13);
  cursor: grab;
  opacity: 1;
  transition: opacity 0.2s;
}
.block-choice.used {
  opacity: 0.3;
  pointer-events: none;
}
.block-choice .block-row {
  display: flex;
}
.block-choice .block-cell {
  width: 24px;
  height: 24px;
  margin: 1px;
  border-radius: 4px;
  border: 1px solid #e0c080;
  background: #fff;
  transition: background 0.2s;
}
.block-choice .block-orange { background: #e67e22 !important; border-color: #e67e22 !important; }
.block-choice .block-blue { background: #3498db !important; border-color: #3498db !important; }
.block-choice .block-green { background: #27ae60 !important; border-color: #27ae60 !important; }
.block-choice .block-red { background: #e74c3c !important; border-color: #e74c3c !important; }
.block-choice .block-purple { background: #8e44ad !important; border-color: #8e44ad !important; }
.block-choice .block-yellow { background: #f1c40f !important; border-color: #f1c40f !important; }
.block-choice .block-cyan { background: #1abc9c !important; border-color: #1abc9c !important; }
.block-choice .block-pink { background: #fd79a8 !important; border-color: #fd79a8 !important; }
.block-choice .block-brown { background: #a0522d !important; border-color: #a0522d !important; }
.block-choice .block-teal { background: #00b894 !important; border-color: #00b894 !important; }
.block-choice .block-lime { background: #b2ff59 !important; border-color: #b2ff59 !important; }
.block-choice .block-violet { background: #6c5ce7 !important; border-color: #6c5ce7 !important; }
.block-drag-preview {
  position: absolute;
  pointer-events: none;
  opacity: 0.7;
  z-index: 10;
  left: 0;
  top: 0;
}
.game-over {
  color: #e67e22;
  font-size: 1.3rem;
  font-weight: bold;
  margin-top: 1.2rem;
}
</style> 