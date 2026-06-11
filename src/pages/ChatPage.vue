<template>
  <div class="chat-wrapper">
    <!-- HEADER -->
    <div class="chat-header">
      <div class="header-avatar">ER</div>
      <div class="header-info">
        <div class="header-name">Electronics Retail</div>
        <div class="header-status">
          <span class="status-dot"></span>
          Live AI assistant
        </div>
      </div>
    </div>

    <!-- MENSAJES -->
    <div class="messages-area" ref="scrollArea">
      <div class="date-divider"><span>Hoy</span></div>
      <div v-for="(msg, i) in messages" :key="i" class="bubble-row" :class="msg.sender">
        <div v-if="msg.sender === 'bot'" class="message-avatar">ER</div>
        <div class="bubble" :class="msg.sender">
          {{ msg.text }}
          <div class="bubble-meta">
            {{ msg.time }}
            <span v-if="msg.sender === 'user'" class="check-icon">✓✓</span>
          </div>
        </div>
      </div>
      <div v-if="loading" class="bubble-row bot">
        <div class="typing-bubble">
          <div class="dot"></div>
          <div class="dot"></div>
          <div class="dot"></div>
        </div>
      </div>
    </div>

    <!-- INPUT -->
    <div class="input-area">
      <textarea
        v-model="input"
        class="msg-input"
        placeholder="Escribe un mensaje"
        @keyup.enter="send"
      />
      <button class="send-btn" @click="send" :disabled="loading">
        <q-icon name="send" color="white" size="18px" />
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, nextTick } from 'vue'
import { api } from 'src/boot/axios'

const messages = ref([])
const input = ref('')
const loading = ref(false)
const scrollArea = ref(null)

function nowTime() {
  const d = new Date()
  return d.toLocaleTimeString('es-CO', { hour: '2-digit', minute: '2-digit' })
}

const send = async () => {
  if (!input.value.trim()) return
  const question = input.value
  messages.value.push({ text: question, sender: 'user', time: nowTime() })
  input.value = ''
  await nextTick()

  scrollArea.value.scrollTo({ top: scrollArea.value.scrollHeight, behavior: 'smooth' })
  loading.value = true

  try {
    const res = await api.post('/chat/', { question })
    messages.value.push({ text: res.data.response, sender: 'bot', time: nowTime() })
    await nextTick()
    scrollArea.value.scrollTo({ top: scrollArea.value.scrollHeight, behavior: 'smooth' })
  } catch {
    messages.value.push({ text: 'Error al conectar 😢', sender: 'bot', time: nowTime() })
  }

  loading.value = false
}
</script>

<style scoped>
.chat-wrapper {
  display: flex;
  flex-direction: column;
  height: 100vh;
  background: radial-gradient(circle at top, #0b1220 0%, #09101a 45%, #081018 100%);
  color: #e6f7ff;
}

.chat-header {
  background: linear-gradient(90deg, #0f3a6b, #142d5a 55%, #091426);
  padding: 14px 18px;
  display: flex;
  align-items: center;
  gap: 14px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
  box-shadow: inset 0 -1px 0 rgba(255, 255, 255, 0.05);
  flex-shrink: 0;
}
.header-avatar {
  width: 46px;
  height: 46px;
  border-radius: 14px;
  background: linear-gradient(135deg, #1d75c4, #0c3d6f);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 18px;
  font-weight: 800;
  letter-spacing: 0.12em;
  color: #d8f4ff;
  box-shadow: 0 0 0 1px rgba(255, 255, 255, 0.08);
  text-transform: uppercase;
}
.header-name {
  font-size: 16px;
  font-weight: 700;
  color: #f5fbff;
  letter-spacing: 0.04em;
}
.header-status {
  font-size: 12px;
  color: #8fd4ff;
  display: flex;
  align-items: center;
  gap: 8px;
}
.status-dot {
  width: 8px;
  height: 8px;
  border-radius: 999px;
  background: #4ce1ff;
  box-shadow: 0 0 10px rgba(76, 225, 255, 0.45);
}

.messages-area {
  flex: 1;
  overflow-y: auto;
  padding: 16px 14px;
  display: flex;
  flex-direction: column;
  gap: 10px;
  background:
    radial-gradient(circle at top, rgba(13, 27, 48, 0.3), transparent 55%),
    linear-gradient(180deg, rgba(5, 11, 22, 0.06), transparent 60%);
  border-left: 1px solid rgba(255, 255, 255, 0.04);
}

.date-divider {
  text-align: center;
  margin: 10px 0;
}
.date-divider span {
  font-size: 11px;
  background: rgba(31, 68, 124, 0.2);
  color: #8ac8ff;
  padding: 6px 12px;
  border-radius: 999px;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.bubble-row {
  display: flex;
  align-items: flex-end;
}
.bubble-row.user {
  justify-content: flex-end;
}
.bubble-row.bot {
  justify-content: flex-start;
}

.bubble {
  max-width: 68%;
  padding: 14px 16px;
  border-radius: 18px;
  font-size: 14px;
  line-height: 1.6;
  word-break: break-word;
  position: relative;
  font-family: 'Roboto Mono', 'Courier New', monospace;
  border: 1px solid rgba(82, 154, 255, 0.14);
  box-shadow: 0 16px 35px rgba(0, 0, 0, 0.18);
  overflow: hidden;
}
.bubble::before {
  content: '';
  position: absolute;
  left: 16px;
  display: none;
  /* top: 12px; */
  font-size: 10px;
  text-transform: uppercase;
  letter-spacing: 0.18em;
  color: rgba(134, 213, 255, 0.75);
}
.bubble.user::before {
  content: 'YOU';
}
.bubble.bot::before {
  content: 'SYSTEM';
}
.bubble.user {
  background: linear-gradient(135deg, rgba(8, 35, 60, 0.96), rgba(10, 44, 78, 0.96));
  color: #e7f7ff;
  border-bottom-right-radius: 4px;
  border-color: rgba(90, 204, 255, 0.32);
}
.bubble.bot {
  background: rgba(3, 15, 28, 0.92);
  color: #d5ecff;
  border-bottom-left-radius: 4px;
  border-color: rgba(115, 188, 255, 0.22);
}
.bubble.user::after,
.bubble.bot::after {
  content: '';
  position: absolute;
  right: 0;
  bottom: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, rgba(45, 145, 255, 0.08), transparent 40%);
  pointer-events: none;
}

.bubble-meta {
  font-size: 10.5px;
  color: #8bc8ff;
  text-align: right;
  margin-top: 10px;
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 6px;
}
.check-icon {
  color: #7cd1ff;
}

.typing-bubble {
  background: rgba(255, 255, 255, 0.04);
  border-radius: 18px;
  padding: 14px 18px;
  display: flex;
  gap: 8px;
  align-items: center;
  border: 1px solid rgba(76, 183, 255, 0.14);
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.02);
}
.dot {
  width: 8px;
  height: 8px;
  background: #78b7ff;
  border-radius: 50%;
  animation: bounce 1.1s infinite;
  box-shadow: 0 0 18px rgba(120, 183, 255, 0.35);
}
.dot:nth-child(2) {
  animation-delay: 0.18s;
}
.dot:nth-child(3) {
  animation-delay: 0.36s;
}
@keyframes bounce {
  0%,
  80%,
  100% {
    transform: translateY(0);
  }
  40% {
    transform: translateY(-5px);
  }
}

.input-area {
  background: rgba(4, 10, 18, 0.95);
  padding: 12px 14px;
  display: flex;
  align-items: center;
  gap: 10px;
  border-top: 1px solid rgba(255, 255, 255, 0.08);
  flex-shrink: 0;
}
.msg-input {
  flex: 1;
  border: none;
  border-radius: 26px;
  padding: 12px 16px;
  font-size: 14px;
  background: rgba(255, 255, 255, 0.06);
  outline: none;
  color: #f3faff;
}
.msg-input::placeholder {
  color: #9abfd8;
}
.send-btn {
  width: 44px;
  height: 44px;
  border-radius: 50%;
  background: #2290ff;
  border: none;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 8px 20px rgba(34, 144, 255, 0.25);
}
.send-btn:hover {
  background: #1a7cdc;
}

.send-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.message-avatar {
  width: 36px;
  height: 36px;
  min-width: 36px;
  border-radius: 50%;
  background: linear-gradient(135deg, #1d75c4, #0c3d6f);
  display: flex;
  align-items: center;
  justify-content: center;
  margin-right: 10px;
  font-size: 18px;
  box-shadow: 0 0 12px rgba(34, 144, 255, 0.3);
}
</style>
