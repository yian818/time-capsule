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
              @input="validateContent"
            ></textarea>
            <div v-if="contentError" class="error-text">{{ contentError }}</div>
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
              @input="validateDays"
            />
            <div v-if="daysError" class="error-text">{{ daysError }}</div>
          </div>

          <button class="btn btn-primary" @click="createCapsule" :disabled="!canCreate || saving">
            {{ saving ? '封存中...' : '封存时光' }}
          </button>
        </div>

        <div v-else-if="showDetail && !loading && selectedCapsule" key="detail" class="detail-section">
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
            <button 
              class="btn btn-danger btn-small" 
              @click="confirmDeleteCapsule(selectedCapsule)"
              :disabled="deleting"
            >
              {{ deleting ? '删除中...' : '删除' }}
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
            <h3 class="capsule-list-title">我的胶囊 ({{ capsules.length }})</h3>
            <TransitionGroup name="list">
              <div
                v-for="capsule in capsules"
                :key="capsule.id"
                class="capsule-item"
              >
                <div class="capsule-item-content" @click="showCapsuleDetail(capsule)">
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
                <button 
                  class="capsule-delete-btn" 
                  @click.stop="confirmDeleteCapsule(capsule)"
                  title="删除此胶囊"
                >
                  ✕
                </button>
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

      <Transition name="fade">
        <div v-if="confirmDialog.show" class="dialog-overlay" @click.self="closeConfirmDialog">
          <div class="dialog">
            <div class="dialog-title">{{ confirmDialog.title }}</div>
            <div class="dialog-content">{{ confirmDialog.message }}</div>
            <div class="dialog-actions">
              <button class="btn btn-secondary btn-small" @click="closeConfirmDialog">
                取消
              </button>
              <button 
                class="btn btn-danger btn-small" 
                @click="executeConfirmAction"
                :disabled="deleting"
              >
                {{ deleting ? '处理中...' : confirmDialog.confirmText }}
              </button>
            </div>
          </div>
        </div>
      </Transition>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, watch, nextTick } from 'vue'

const STORAGE_KEY = 'time_capsule_data'
const STORAGE_VERSION = '1.0.0'
const STORAGE_WRITE_LOCK_KEY = 'time_capsule_write_lock'

const capsules = ref([])
const newCapsule = ref({
  content: '',
  days: 1
})
const contentError = ref('')
const daysError = ref('')
const showDetail = ref(false)
const selectedCapsuleId = ref(null)
const loading = ref(true)
const saving = ref(false)
const opening = ref(false)
const deleting = ref(false)
const message = ref({
  show: false,
  text: '',
  type: 'success'
})

const confirmDialog = ref({
  show: false,
  title: '',
  message: '',
  confirmText: '确认',
  action: null
})

let countdownTimer = null
let messageTimer = null
let storageEventHandler = null
let currentWriteLock = null

const selectedCapsule = computed(() => {
  if (!selectedCapsuleId.value) return null
  return capsules.value.find(c => c.id === selectedCapsuleId.value) || null
})

const canCreate = computed(() => {
  return newCapsule.value.content.trim() !== '' && 
         newCapsule.value.days >= 1 && 
         newCapsule.value.days <= 3650 &&
         !contentError.value &&
         !daysError.value
})

function showMessage(text, type = 'success', duration = 3000) {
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
  }, duration)
}

function validateContent() {
  const content = newCapsule.value.content.trim()
  if (content.length > 10000) {
    contentError.value = '内容过长，最多支持 10000 字'
  } else if (content.length === 0) {
    contentError.value = ''
  } else {
    contentError.value = ''
  }
}

function validateDays() {
  const days = newCapsule.value.days
  if (days < 1) {
    daysError.value = '最少封存 1 天'
  } else if (days > 3650) {
    daysError.value = '最多封存 3650 天（约10年）'
  } else if (!Number.isInteger(days)) {
    daysError.value = '请输入整数'
  } else {
    daysError.value = ''
  }
}

function generateStorageId() {
  return `tc_${Date.now()}_${Math.random().toString(36).substring(2, 9)}`
}

function acquireWriteLock() {
  const lockId = generateStorageId()
  const now = Date.now()
  const lockData = {
    id: lockId,
    timestamp: now,
    expires: now + 5000
  }
  
  try {
    const existingLock = localStorage.getItem(STORAGE_WRITE_LOCK_KEY)
    if (existingLock) {
      const existing = JSON.parse(existingLock)
      if (existing.expires > now) {
        return null
      }
    }
    
    localStorage.setItem(STORAGE_WRITE_LOCK_KEY, JSON.stringify(lockData))
    currentWriteLock = lockId
    return lockId
  } catch (e) {
    console.error('获取写入锁失败:', e)
    return null
  }
}

function releaseWriteLock() {
  if (currentWriteLock) {
    try {
      const lockData = localStorage.getItem(STORAGE_WRITE_LOCK_KEY)
      if (lockData) {
        const lock = JSON.parse(lockData)
        if (lock.id === currentWriteLock) {
          localStorage.removeItem(STORAGE_WRITE_LOCK_KEY)
        }
      }
    } catch (e) {
      console.error('释放写入锁失败:', e)
    }
    currentWriteLock = null
  }
}

function buildStorageData() {
  return {
    version: STORAGE_VERSION,
    lastUpdated: Date.now(),
    capsules: capsules.value.map(c => ({
      id: c.id,
      content: c.content,
      createdAt: c.createdAt,
      days: c.days,
      opened: c.opened,
      openedAt: c.openedAt
    }))
  }
}

function parseStorageData(data) {
  if (!data) return null
  
  try {
    const parsed = JSON.parse(data)
    
    if (Array.isArray(parsed)) {
      return {
        version: '0.0.0',
        lastUpdated: Date.now(),
        capsules: parsed
      }
    }
    
    if (parsed && typeof parsed === 'object' && Array.isArray(parsed.capsules)) {
      return parsed
    }
    
    return null
  } catch (e) {
    console.error('解析存储数据失败:', e)
    return null
  }
}

function loadCapsules() {
  try {
    const data = localStorage.getItem(STORAGE_KEY)
    const parsed = parseStorageData(data)
    
    if (parsed && Array.isArray(parsed.capsules)) {
      capsules.value = parsed.capsules
        .map(c => validateAndMigrateCapsule(c))
        .filter(c => c !== null)
        .sort((a, b) => b.createdAt - a.createdAt)
    } else {
      capsules.value = []
    }
  } catch (e) {
    console.error('加载数据失败:', e)
    capsules.value = []
    showMessage('数据加载失败，已重置为初始状态', 'error')
  }
}

function validateAndMigrateCapsule(capsule) {
  if (!capsule || typeof capsule !== 'object') return null
  if (typeof capsule.id !== 'string' || !capsule.id) return null
  if (typeof capsule.content !== 'string') return null
  if (typeof capsule.createdAt !== 'number' || capsule.createdAt <= 0) return null
  if (typeof capsule.days !== 'number' || capsule.days < 1) return null
  if (typeof capsule.opened !== 'boolean') {
    capsule.opened = false
  }
  if (capsule.openedAt !== null && (typeof capsule.openedAt !== 'number' || capsule.openedAt <= 0)) {
    capsule.openedAt = null
  }
  
  return {
    id: capsule.id,
    content: capsule.content,
    createdAt: capsule.createdAt,
    days: capsule.days,
    opened: capsule.opened,
    openedAt: capsule.openedAt
  }
}

function saveCapsules() {
  const lockId = acquireWriteLock()
  if (!lockId) {
    showMessage('系统繁忙，请稍后再试', 'warning')
    return false
  }

  try {
    const storageData = buildStorageData()
    localStorage.setItem(STORAGE_KEY, JSON.stringify(storageData))
    return true
  } catch (e) {
    console.error('保存数据失败:', e)
    
    if (e.name === 'QuotaExceededError' || e.code === 22) {
      showMessage('存储空间不足，请删除一些胶囊', 'error')
    } else {
      showMessage('保存失败，请检查浏览器存储权限', 'error')
    }
    return false
  } finally {
    releaseWriteLock()
  }
}

function handleStorageChange(event) {
  if (event.key === STORAGE_KEY && event.newValue !== event.oldValue) {
    if (currentWriteLock) {
      return
    }
    
    nextTick(() => {
      loadCapsules()
      
      if (selectedCapsuleId.value && selectedCapsule.value) {
        showMessage('数据已从其他标签页同步', 'warning', 2000)
      }
    })
  }
}

async function createCapsule() {
  if (!canCreate.value || saving.value) return

  saving.value = true
  validateContent()
  validateDays()
  
  try {
    await new Promise(resolve => setTimeout(resolve, 300))
    
    const now = Date.now()
    const capsule = {
      id: generateStorageId(),
      content: newCapsule.value.content.trim(),
      createdAt: now,
      days: Math.max(1, Math.min(3650, Math.floor(newCapsule.value.days))),
      opened: false,
      openedAt: null
    }

    capsules.value.unshift(capsule)
    
    if (saveCapsules()) {
      newCapsule.value = {
        content: '',
        days: 1
      }
      contentError.value = ''
      daysError.value = ''
      showMessage('✨ 胶囊已成功封存，等待时间的礼物', 'success')
    }
  } finally {
    saving.value = false
  }
}

function confirmDeleteCapsule(capsule) {
  if (!capsule) return
  
  confirmDialog.value = {
    show: true,
    title: '确认删除',
    message: `确定要删除这个时光胶囊吗？\n封存时间：${formatDate(capsule.createdAt)}\n\n此操作无法撤销。`,
    confirmText: '删除',
    action: () => deleteCapsule(capsule.id)
  }
}

function closeConfirmDialog() {
  confirmDialog.value = {
    show: false,
    title: '',
    message: '',
    confirmText: '确认',
    action: null
  }
}

async function executeConfirmAction() {
  if (confirmDialog.value.action) {
    await confirmDialog.value.action()
  }
  closeConfirmDialog()
}

async function deleteCapsule(capsuleId) {
  if (deleting.value) return
  
  deleting.value = true
  
  try {
    await new Promise(resolve => setTimeout(resolve, 200))
    
    const index = capsules.value.findIndex(c => c.id === capsuleId)
    if (index === -1) {
      showMessage('胶囊不存在', 'error')
      return
    }
    
    if (selectedCapsuleId.value === capsuleId) {
      backToList()
    }
    
    capsules.value.splice(index, 1)
    
    if (saveCapsules()) {
      showMessage('胶囊已删除', 'success')
    }
  } finally {
    deleting.value = false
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
      
      if (saveCapsules()) {
        showMessage('🎁 成功打开时光胶囊！', 'success')
      }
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
  
  const hasLockedCapsules = capsules.value.some(c => !c.opened && !isCapsuleReady(c))
  if (!hasLockedCapsules) {
    return
  }
  
  countdownTimer = setInterval(() => {
    const stillLocked = capsules.value.some(c => !c.opened && !isCapsuleReady(c))
    if (!stillLocked && countdownTimer) {
      clearInterval(countdownTimer)
      countdownTimer = null
    }
  }, 60000)
}

onMounted(async () => {
  loading.value = true
  try {
    await new Promise(resolve => setTimeout(resolve, 300))
    loadCapsules()
    startCountdownTimer()
    
    storageEventHandler = (e) => handleStorageChange(e)
    window.addEventListener('storage', storageEventHandler)
  } finally {
    loading.value = false
  }
})

onUnmounted(() => {
  if (countdownTimer) {
    clearInterval(countdownTimer)
    countdownTimer = null
  }
  if (messageTimer) {
    clearTimeout(messageTimer)
    messageTimer = null
  }
  if (storageEventHandler) {
    window.removeEventListener('storage', storageEventHandler)
    storageEventHandler = null
  }
  releaseWriteLock()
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

.error-text {
  color: #dc3545;
  font-size: 0.85rem;
  margin-top: 5px;
  letter-spacing: 1px;
}

.btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
  transform: none !important;
}

.btn-danger {
  background: linear-gradient(135deg, #f56565 0%, #e53e3e 100%);
  color: white;
}

.btn-danger:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(245, 101, 101, 0.3);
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

.capsule-item {
  position: relative;
  display: flex;
  align-items: flex-start;
  gap: 10px;
}

.capsule-item-content {
  flex: 1;
  cursor: pointer;
}

.capsule-delete-btn {
  width: 28px;
  height: 28px;
  border: none;
  border-radius: 50%;
  background: rgba(220, 53, 69, 0.1);
  color: #dc3545;
  font-size: 14px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s ease;
  flex-shrink: 0;
  margin-top: 5px;
}

.capsule-delete-btn:hover {
  background: rgba(220, 53, 69, 0.2);
  transform: scale(1.1);
}

.dialog-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  padding: 20px;
}

.dialog {
  background: white;
  border-radius: 16px;
  padding: 24px;
  max-width: 400px;
  width: 100%;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.15);
}

.dialog-title {
  font-size: 1.1rem;
  font-weight: 600;
  color: #2c3e50;
  margin-bottom: 12px;
  letter-spacing: 1px;
}

.dialog-content {
  color: #5a6c7d;
  font-size: 0.95rem;
  line-height: 1.6;
  white-space: pre-line;
  margin-bottom: 20px;
}

.dialog-actions {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
}
</style>
