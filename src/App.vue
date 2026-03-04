<template>
  <div class="scada-container">
    <!-- ЛЕВАЯ ЧАСТЬ: МНЕМОСХЕМА -->
    <div class="svg-panel" :class="{ 'is-picking': isPickingCoords }">
      <div class="panel-header">
        <h2>Мнемосхема: СА.142 ША24</h2>
        <span v-if="isPickingCoords" class="status-badge">🎯 Режим выбора координат: кликните на схему</span>
      </div>

      <div class="canvas-wrapper">
        <svg ref="svgRef" viewBox="0 0 500 600" class="cabinet-svg" @click="handleSvgClick">
          <!-- Отрисовка контура шкафа -->
          <rect x="50" y="50" width="400" height="500" fill="#f1f5f9" stroke="#475569" stroke-width="3" rx="8" />
          <line x1="50" y1="100" x2="450" y2="100" stroke="#475569" stroke-width="1" />
          <text x="250" y="80" text-anchor="middle" font-weight="bold" fill="#1e293b">ШКАФ АВТОМАТИКИ СА.142 ША24</text>

          <!-- Отрисовка датчиков из массива -->
          <g v-for="sensor in sensors" :key="sensor.id" class="sensor-group">
            <!-- Индикатор состояния -->
            <circle :cx="sensor.x" :cy="sensor.y" r="10" :class="['sensor-dot', sensor.status]" stroke="#0f172a"
              stroke-width="1.5" />
            <!-- KKS Код -->
            <text :x="sensor.x + 15" :y="sensor.y - 6" class="kks-label">{{ sensor.kks }}</text>
            <!-- Текущее значение и ед.изм -->
            <text :x="sensor.x + 15" :y="sensor.y + 10" class="value-label">
              {{ sensor.current_val }} {{ sensor.unit }}
            </text>
            <!-- Маленькая подсказка диапазона (min/max) -->
            <text :x="sensor.x + 15" :y="sensor.y + 22" class="range-label">
              [{{ sensor.min_val }}...{{ sensor.max_val }}]
            </text>
          </g>
        </svg>
      </div>
    </div>

    <!-- ПРАВАЯ ПАНЕЛЬ: УПРАВЛЕНИЕ -->
    <div class="control-panel">
      <h2>Конфигурация сигнала</h2>

      <form @submit.prevent="saveSensor" class="sensor-form">
        <div class="form-group">
          <label>KKS код:</label>
          <input v-model="newSensor.kks" type="text" placeholder="10JEB10CP001A" required />
        </div>

        <div class="form-group">
          <label>Описание:</label>
          <textarea v-model="newSensor.description" rows="2" placeholder="Назначение датчика"></textarea>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label>Ед. изм.:</label>
            <input v-model="newSensor.unit" type="text" placeholder="МПа, °C..." required />
          </div>
          <div class="form-group">
            <label>Тип:</label>
            <select v-model="newSensor.type">
              <option value="AI">AI (Аналоговый)</option>
              <option value="CV">CV (Клапан)</option>
              <option value="BI">BI (Дискретный)</option>
            </select>
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label>Мин (Scale):</label>
            <input v-model.number="newSensor.min_val" type="number" step="0.1" />
          </div>
          <div class="form-group">
            <label>Макс (Scale):</label>
            <input v-model.number="newSensor.max_val" type="number" step="0.1" />
          </div>
        </div>

        <div class="form-group">
          <label>Позиционирование (X, Y):</label>
          <div class="coord-picker-box">
            <div class="coords-display">
              <span>X: {{ newSensor.x || '?' }}</span>
              <span>Y: {{ newSensor.y || '?' }}</span>
            </div>
            <button type="button" @click="startPicking" :class="['pick-btn', { 'active': isPickingCoords }]">
              {{ isPickingCoords ? 'Ожидание клика...' : 'Указать на схеме 🎯' }}
            </button>
          </div>
        </div>

        <button type="submit" class="submit-btn" :disabled="!newSensor.x || !newSensor.y">
          Добавить в систему
        </button>
      </form>

      <div class="data-preview">
        <h3>Всего сигналов в памяти: {{ sensors.length }}</h3>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      isPickingCoords: false,
      newSensor: {
        kks: '',
        description: '',
        type: 'AI',
        unit: '',
        min_val: 0,
        max_val: 100,
        x: null,
        y: null
      },
      sensors: [
        {
          "id": 1,
          "kks": "10JEB10CP001A",
          "cabinet": "СА.142 ША24 (Сборка B1)",
          "description": "Давление воды ПК на входе в двигатель",
          "type": "AI",
          "x": 150,
          "y": 120,
          "min_val": 0,
          "max_val": 2.5,
          "current_val": 1.8,
          "unit": "МПа",
          "status": "normal"
        },
        {
          "id": 2,
          "kks": "10PJA21CF001A",
          "cabinet": "СА.142 ША24 (Сборка B1)",
          "description": "Расход на 10JEB10AT001",
          "type": "AI",
          "x": 150,
          "y": 200,
          "min_val": 0,
          "max_val": 16.0,
          "current_val": 12.4,
          "unit": "м³/ч",
          "status": "normal"
        },
        {
          "id": 3,
          "kks": "10JEB10CS001A",
          "cabinet": "СА.142 ША24 (Сборка B1)",
          "description": "Частота вращения ротора двигателя",
          "type": "AI",
          "x": 300,
          "y": 120,
          "min_val": 10,
          "max_val": 1500,
          "current_val": 1495,
          "unit": "об/мин",
          "status": "normal"
        },
        {
          "id": 4,
          "kks": "10JEC11CT001B",
          "cabinet": "СА.142 ША24 (Сборка B2)",
          "description": "Температура теплоносителя в горячей нитке петли",
          "type": "AI",
          "x": 300,
          "y": 280,
          "min_val": 0,
          "max_val": 400,
          "current_val": 320,
          "unit": "°C",
          "status": "normal"
        },
        {
          "id": 5,
          "kks": "10LCQ15AA201",
          "cabinet": "СА.142 ША24 (Сборка B1)",
          "description": "Клапан регулирующий на трубопроводе очищенной продувки",
          "type": "CV",
          "x": 225,
          "y": 380,
          "min_val": 0,
          "max_val": 100,
          "current_val": 45.0,
          "unit": "%",
          "status": "normal"
        }
      ]
    }
  },
  methods: {
    startPicking() {
      this.isPickingCoords = true;
    },
    handleSvgClick(event) {
      if (!this.isPickingCoords) return;
      const svgElement = this.$refs.svgRef;
      const CTM = svgElement.getScreenCTM();
      const clickX = (event.clientX - CTM.e) / CTM.a;
      const clickY = (event.clientY - CTM.f) / CTM.d;
      this.newSensor.x = Math.round(clickX);
      this.newSensor.y = Math.round(clickY);
      this.isPickingCoords = false;
    },
    saveSensor() {
      this.sensors.push({
        id: Date.now(),
        ...this.newSensor,
        current_val: this.newSensor.min_val,
        status: 'normal'
      });
      this.newSensor.x = null;
      this.newSensor.y = null;
      this.newSensor.kks = '';
    }
  }
}
</script>

<style scoped>
.scada-container {
  display: flex;
  gap: 24px;
  padding: 24px;
  background-color: #f1f5f9;
  min-height: 100vh;
  font-family: 'Inter', system-ui, sans-serif;
  color: #1e293b;
}

.svg-panel {
  flex: 3;
  background: white;
  border-radius: 12px;
  box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1);
  padding: 20px;
  display: flex;
  flex-direction: column;
}

.panel-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 15px;
}

.status-badge {
  background: #fef3c7;
  color: #92400e;
  padding: 4px 12px;
  border-radius: 20px;
  font-size: 0.85rem;
  font-weight: 600;
  border: 1px solid #fcd34d;
}

.canvas-wrapper {
  background: #f8fafc;
  border-radius: 8px;
  border: 1px inset #e2e8f0;
  overflow: hidden;
}

.cabinet-svg {
  width: 100%;
  height: auto;
  display: block;
}

.is-picking .cabinet-svg {
  cursor: crosshair;
}

.sensor-dot {
  transition: all 0.3s;
}

.sensor-dot.normal {
  fill: #22c55e;
}

.sensor-dot.warning {
  fill: #f59e0b;
}

.sensor-dot.alarm {
  fill: #ef4444;
}

.kks-label {
  font-size: 11px;
  font-weight: 600;
  fill: #475569;
  font-family: monospace;
}

.value-label {
  font-size: 13px;
  font-weight: 800;
  fill: #0f172a;
}

.range-label {
  font-size: 9px;
  fill: #94a3b8;
}

.control-panel {
  flex: 1;
  background: white;
  border-radius: 12px;
  box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1);
  padding: 24px;
  max-width: 400px;
}

.sensor-form {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
}

label {
  font-size: 0.85rem;
  font-weight: 600;
  color: #64748b;
}

input,
textarea,
select {
  padding: 10px;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
  font-size: 0.95rem;
}

.coord-picker-box {
  display: flex;
  align-items: center;
  gap: 10px;
  background: #f8fafc;
  padding: 8px;
  border-radius: 6px;
  border: 1px dashed #cbd5e1;
}

.coords-display {
  flex: 1;
  font-family: monospace;
  font-size: 0.9rem;
  color: #334155;
}

.pick-btn {
  background: white;
  border: 1px solid #3b82f6;
  color: #3b82f6;
  padding: 6px 12px;
  border-radius: 4px;
  font-size: 0.8rem;
  cursor: pointer;
}

.pick-btn.active {
  background: #3b82f6;
  color: white;
  animation: pulse 1.5s infinite;
}

@keyframes pulse {
  0% {
    opacity: 1;
  }

  50% {
    opacity: 0.6;
  }

  100% {
    opacity: 1;
  }
}

.submit-btn {
  background: #0f172a;
  color: white;
  padding: 12px;
  border-radius: 6px;
  font-weight: 600;
  cursor: pointer;
  margin-top: 10px;
}

.submit-btn:disabled {
  background: #cbd5e1;
  cursor: not-allowed;
}

.data-preview {
  margin-top: 20px;
  padding-top: 20px;
  border-top: 1px solid #e2e8f0;
}
</style>