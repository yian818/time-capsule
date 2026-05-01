<template>
  <div id="app">
    <div class="container">
      <h1 class="title">时光胶囊</h1>
      
      <Transition name="fade">
        <div v-if="message.show" :class="['message', `message-${message.type}`]">
          {{ message.text }}
        </div>
      </Transition>

      <Transition name="fade">
        <div v-if="loading" class="loading-state">
          <div class="loading-spinner"></div>
          <div class="loading-text">加载中...</div>
        </div>
      </Transition>

      <Transition name="slide">
        <div v-if="!showDetail && !loading" key="list" class="create-section">
          <div class="form-group">
            <label class="form-label">此刻的心情</label>
            <textarea
              v-model="newCapsule.content"
              class="textarea"
              placeholder="写下你想对未来的自己说的话..."
              :disabled="saving"
            ></textarea>
          </div>

          <div class="form-group">
            <label class="form-label">封存天数</label>
            <input
              v-model.number="newCapsule.days"
              type="number"
              min="1"
              max="3650"
              class="input"
              placeholder="输入封存天数（1-3650）"
              :disabled="saving"
            />
          </div>

          <button class="btn btn-primary" @click="createCapsule" :disabled="!canCreate || saving">
            {{ saving ? '封存中...' : '封存时光' }}
          </button>
        </div>

        <div v-else-if="showDetail && !loading" key="detail" class="detail-section">
          <div class="capsule-header">
            <span class="capsule-date">{{ formatDate(selectedCapsule.createdAt) }}</span>
            <span class="capsule-status" :class="getStatusClass(selectedCapsule)">
              {{ getStatusText(selectedCapsule) }}
            </span>
          </div>

          <Transition name="fade">
            <div v-if="isCapsuleOpened(selectedCapsule)" class="capsule-content">
              {{ selectedCapsule.content }}
            </div>

            <div v-else-if="isCapsuleReady(selectedCapsule)" class="capsule-countdown">
              🎁 时光已到，可以打开胶囊了
            </div>

            <div v-else class="capsule-countdown">
              ⏳ 还需等待 {{ getRemainingDays(selectedCapsule) }} 天
              <span v-if="getRemainingHours(selectedCapsule) > 0">
                {{ getRemainingHours(selectedCapsule) }} 小时
              </span>
            </div>
          </Transition>

          <div class="capsule-actions">
            <button
              v-if="isCapsuleReady(selectedCapsule) && !isCapsuleOpened(selectedCapsule)"
              class="btn btn-primary btn-small"
              @click="openCapsule"
              :disabled="opening"
            >
              {{ opening ? '打开中...' : '打开胶囊' }}
            </button>
            <button class="btn btn-secondary btn-small" @click="backToList">
              返回
            </button>
          </div>
        </div>
      </Transition>

      <template v-if="!showDetail && !loading">
        <Transition name="fade">
          <div v-if="capsules.length > 0" class="capsule-list">
            <h3 class="capsule-list-title">我的胶囊</h3>
            <TransitionGroup name="list">
              <div
                v-for="capsule in capsules"
                :key="capsule.id"
                class="capsule-item"
                @click="showCapsuleDetail(capsule)"
              >
                <div class="capsule-header">
                  <span class="capsule-date">{{ formatDate(capsule.createdAt) }}</span>
                  <span class="capsule-status" :class="getStatusClass(capsule)">
                    {{ getStatusText(capsule) }}
                  </span>
                </div>
                <div class="capsule-countdown">
                  {{ getCountdownText(capsule) }}
                </div>
              </div>
            </TransitionGroup>
          </div>
        </Transition>

        <Transition name="fade">
          <div v-if="capsules.length === 0" class="empty-state">
            <div class="empty-icon">📝</div>
            <div class="empty-text">还没有时光胶囊</div>
            <div class="empty-text" style="margin-top: 8px; font-size: 0.85rem;">
              写下此刻的心情，留给未来的自己
            </div>
          </div>
        </Transition>
      </template>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, watch } from 'vue'

const STORAGE_KEY = 'time_capsule_data'

const capsules = ref([])
const newCapsule = ref({
  content: '',
  days: 1
})
const showDetail = ref(false)
const selectedCapsuleId = ref(null)
const loading = ref(true)
const saving = ref(false)
const opening = ref(false)
const message = ref({
  show: false,
  text: '',
  type: 'success'
})

let countdownTimer = null
let messageTimer = null

const selectedCapsule = computed(() => {
  if (!selectedCapsuleId.value) return null
  return capsules.value.find(c => c.id === selectedCapsuleId.value) || null
})

const canCreate = computed(() => {
  return newCapsule.value.content.trim() !== '' && 
         newCapsule.value.days >= 1 && 
         newCapsule.value.days <= 3650
})

function showMessage(text, type = 'success') {
  if (messageTimer) {
    clearTimeout(messageTimer)
  }
  message.value = {
    show: true,
    text,
    type
  }
  messageTimer = setTimeout(() => {
    message.value.show = false
  }, 3000)
}

function loadCapsules() {
  try {
    const data = localStorage.getItem(STORAGE_KEY)
    if (data) {
      const parsed = JSON.parse(data)
      if (Array.isArray(parsed)) {
        capsules.value = parsed
      } else {
        capsules.value = []
      }
    } else {
      capsules.value = []
    }
  } catch (e) {
    console.error('加载数据失败:', e)
    capsules.value = []
  }
}

function saveCapsules() {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(capsules.value))
    return true
  } catch (e) {
    console.error('保存数据失败:', e)
    showMessage('保存失败，请检查浏览器存储权限', 'error')
    return false
  }
}

async function createCapsule() {
  if (!canCreate.value || saving.value) return

  saving.value = true
  
  try {
    await new Promise(resolve => setTimeout(resolve, 300))
    
    const now = Date.now()
    const capsule = {
      id: now.toString(),
      content: newCapsule.value.content.trim(),
      createdAt: now,
      days: newCapsule.value.days,
      opened: false,
      openedAt: null
    }

    capsules.value.unshift(capsule)
    
    if (saveCapsules()) {
      newCapsule.value = {
        content: '',
        days: 1
      }
      showMessage('✨ 胶囊已成功封存，等待时间的礼物', 'success')
    }
  } finally {
    saving.value = false
  }
}

function getUnlockTime(capsule) {
  return capsule.createdAt + capsule.days * 24 * 60 * 60 * 1000
}

function isCapsuleReady(capsule) {
  if (!capsule) return false
  const now = Date.now()
  return now >= getUnlockTime(capsule)
}

function isCapsuleOpened(capsule) {
  if (!capsule) return false
  return capsule.opened
}

function getRemainingTime(capsule) {
  if (!capsule) return { days: 0, hours: 0, minutes: 0 }
  const now = Date.now()
  const unlockTime = getUnlockTime(capsule)
  const remaining = unlockTime - now
  
  if (remaining <= 0) {
    return { days: 0, hours: 0, minutes: 0 }
  }
  
  const days = Math.floor(remaining / (24 * 60 * 60 * 1000))
  const hours = Math.floor((remaining % (24 * 60 * 60 * 1000)) / (60 * 60 * 1000))
  const minutes = Math.floor((remaining % (60 * 60 * 1000)) / (60 * 1000))
  
  return { days, hours, minutes }
}

function getRemainingDays(capsule) {
  return getRemainingTime(capsule).days
}

function getRemainingHours(capsule) {
  return getRemainingTime(capsule).hours
}

function getStatusClass(capsule) {
  if (!capsule) return ''
  if (capsule.opened) return 'status-opened'
  if (isCapsuleReady(capsule)) return 'status-ready'
  return 'status-locked'
}

function getStatusText(capsule) {
  if (!capsule) return ''
  if (capsule.opened) return '已开启'
  if (isCapsuleReady(capsule)) return '待开启'
  return '封存中'
}

function getCountdownText(capsule) {
  if (!capsule) return ''
  if (capsule.opened) return '📖 已读取'
  if (isCapsuleReady(capsule)) return '🎁 时光已到，可以打开'
  const { days, hours } = getRemainingTime(capsule)
  let text = `⏳ 还需等待 ${days} 天`
  if (days === 0 && hours > 0) {
    text = `⏳ 还需等待 ${hours} 小时`
  } else if (days > 0 && hours > 0) {
    text += ` ${hours} 小时`
  }
  return text
}

function formatDate(timestamp) {
  const date = new Date(timestamp)
  const year = date.getFullYear()
  const month = String(date.getMonth() + 1).padStart(2, '0')
  const day = String(date.getDate()).padStart(2, '0')
  const hours = String(date.getHours()).padStart(2, '0')
  const minutes = String(date.getMinutes()).padStart(2, '0')
  return `${year}-${month}-${day} ${hours}:${minutes}`
}

function showCapsuleDetail(capsule) {
  selectedCapsuleId.value = capsule.id
  showDetail.value = true
}

async function openCapsule() {
  if (!selectedCapsule.value || !isCapsuleReady(selectedCapsule.value) || opening.value) return

  opening.value = true
  
  try {
    await new Promise(resolve => setTimeout(resolve, 300))
    
    const index = capsules.value.findIndex(c => c.id === selectedCapsuleId.value)
    if (index !== -1) {
      capsules.value[index].opened = true
      capsules.value[index].openedAt = Date.now()
      saveCapsules()
      showMessage('🎁 成功打开时光胶囊！', 'success')
    }
  } finally {
    opening.value = false
  }
}

function backToList() {
  showDetail.value = false
  selectedCapsuleId.value = null
}

function startCountdownTimer() {
  if (countdownTimer) {
    clearInterval(countdownTimer)
  }
  countdownTimer = setInterval(() => {
    const hasLockedCapsules = capsules.value.some(c => !c.opened && !isCapsuleReady(c))
    if (!hasLockedCapsules && countdownTimer) {
      clearInterval(countdownTimer)
      countdownTimer = null
    }
  }, 60000)
}

onMounted(async () => {
  loading.value = true
  try {
    await new Promise(resolve => setTimeout(resolve, 500))
    loadCapsules()
    startCountdownTimer()
  } finally {
    loading.value = false
  }
})

onUnmounted(() => {
  if (countdownTimer) {
    clearInterval(countdownTimer)
  }
  if (messageTimer) {
    clearTimeout(messageTimer)
  }
})

watch(() => capsules.value.length, () => {
  startCountdownTimer()
}, { deep: false })
</script>

<style>
.loading-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 60px 20px;
}

.loading-spinner {
  width: 40px;
  height: 40px;
  border: 3px solid rgba(168, 197, 219, 0.3);
  border-top-color: #667eea;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

.loading-text {
  margin-top: 15px;
  color: #8a9ba8;
  font-size: 0.9rem;
  letter-spacing: 2px;
}

.message {
  text-align: center;
  padding: 15px 20px;
  border-radius: 10px;
  margin-bottom: 20px;
  letter-spacing: 1px;
  font-size: 0.95rem;
}

.message-success {
  background: rgba(40, 167, 69, 0.1);
  color: #28a745;
  border: 1px solid rgba(40, 167, 69, 0.2);
}

.message-error {
  background: rgba(220, 53, 69, 0.1);
  color: #dc3545;
  border: 1px solid rgba(220, 53, 69, 0.2);
}

.message-warning {
  background: rgba(255, 193, 7, 0.1);
  color: #d39e00;
  border: 1px solid rgba(255, 193, 7, 0.2);
}

.btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
  transform: none !important;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

.slide-enter-active,
.slide-leave-active {
  transition: all 0.3s ease;
}

.slide-enter-from {
  opacity: 0;
  transform: translateX(30px);
}

.slide-leave-to {
  opacity: 0;
  transform: translateX(-30px);
}

.list-enter-active,
.list-leave-active {
  transition: all 0.3s ease;
}

.list-enter-from,
.list-leave-to {
  opacity: 0;
  transform: translateX(30px);
}

.list-move {
  transition: transform 0.3s ease;
}

.textarea:disabled,
.input:disabled {
  background: rgba(240, 240, 240, 0.7);
  cursor: not-allowed;
}
</style>
