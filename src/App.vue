<template>
  <div id="app">
    <div class="container">
      <h1 class="title">时光胶囊</h1>
      
      <div v-if="showSuccess" class="success-message fade-enter-active fade-leave-active">
        ✨ 胶囊已成功封存，等待时间的礼物
      </div>

      <div v-if="!showDetail" class="create-section">
        <div class="form-group">
          <label class="form-label">此刻的心情</label>
          <textarea
            v-model="newCapsule.content"
            class="textarea"
            placeholder="写下你想对未来的自己说的话..."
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
          />
        </div>

        <button class="btn btn-primary" @click="createCapsule" :disabled="!canCreate">
          封存时光
        </button>
      </div>

      <div v-else class="detail-section">
        <div class="capsule-header">
          <span class="capsule-date">{{ formatDate(selectedCapsule.createdAt) }}</span>
          <span class="capsule-status" :class="getStatusClass(selectedCapsule)">
            {{ getStatusText(selectedCapsule) }}
          </span>
        </div>

        <div v-if="isCapsuleOpened(selectedCapsule)" class="capsule-content">
          {{ selectedCapsule.content }}
        </div>

        <div v-else-if="isCapsuleReady(selectedCapsule)" class="capsule-countdown">
          🎁 时光已到，可以打开胶囊了
        </div>

        <div v-else class="capsule-countdown">
          ⏳ 还需等待 {{ getRemainingDays(selectedCapsule) }} 天
        </div>

        <div class="capsule-actions">
          <button
            v-if="isCapsuleReady(selectedCapsule) && !isCapsuleOpened(selectedCapsule)"
            class="btn btn-primary btn-small"
            @click="openCapsule"
          >
            打开胶囊
          </button>
          <button class="btn btn-secondary btn-small" @click="backToList">
            返回
          </button>
        </div>
      </div>

      <div v-if="!showDetail && capsules.length > 0" class="capsule-list">
        <h3 class="capsule-list-title">我的胶囊</h3>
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
      </div>

      <div v-if="!showDetail && capsules.length === 0" class="empty-state">
        <div class="empty-icon">📝</div>
        <div class="empty-text">还没有时光胶囊</div>
        <div class="empty-text" style="margin-top: 8px; font-size: 0.85rem;">
          写下此刻的心情，留给未来的自己
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

const STORAGE_KEY = 'time_capsule_data'

const capsules = ref([])
const newCapsule = ref({
  content: '',
  days: 1
})
const showDetail = ref(false)
const selectedCapsule = ref(null)
const showSuccess = ref(false)

const canCreate = computed(() => {
  return newCapsule.value.content.trim() !== '' && 
         newCapsule.value.days >= 1 && 
         newCapsule.value.days <= 3650
})

onMounted(() => {
  loadCapsules()
})

function loadCapsules() {
  try {
    const data = localStorage.getItem(STORAGE_KEY)
    if (data) {
      capsules.value = JSON.parse(data)
    }
  } catch (e) {
    console.error('加载数据失败:', e)
    capsules.value = []
  }
}

function saveCapsules() {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(capsules.value))
  } catch (e) {
    console.error('保存数据失败:', e)
  }
}

function createCapsule() {
  if (!canCreate.value) return

  const capsule = {
    id: Date.now().toString(),
    content: newCapsule.value.content.trim(),
    createdAt: Date.now(),
    days: newCapsule.value.days,
    opened: false,
    openedAt: null
  }

  capsules.value.unshift(capsule)
  saveCapsules()

  newCapsule.value = {
    content: '',
    days: 1
  }

  showSuccess.value = true
  setTimeout(() => {
    showSuccess.value = false
  }, 3000)
}

function isCapsuleReady(capsule) {
  const now = Date.now()
  const unlockTime = capsule.createdAt + capsule.days * 24 * 60 * 60 * 1000
  return now >= unlockTime
}

function isCapsuleOpened(capsule) {
  return capsule.opened
}

function getRemainingDays(capsule) {
  const now = Date.now()
  const unlockTime = capsule.createdAt + capsule.days * 24 * 60 * 60 * 1000
  const remaining = unlockTime - now
  if (remaining <= 0) return 0
  return Math.ceil(remaining / (24 * 60 * 60 * 1000))
}

function getStatusClass(capsule) {
  if (capsule.opened) return 'status-opened'
  if (isCapsuleReady(capsule)) return 'status-ready'
  return 'status-locked'
}

function getStatusText(capsule) {
  if (capsule.opened) return '已开启'
  if (isCapsuleReady(capsule)) return '待开启'
  return '封存中'
}

function getCountdownText(capsule) {
  if (capsule.opened) return '📖 已读取'
  if (isCapsuleReady(capsule)) return '🎁 时光已到，可以打开'
  const remaining = getRemainingDays(capsule)
  return `⏳ 还需等待 ${remaining} 天`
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
  selectedCapsule.value = { ...capsule }
  showDetail.value = true
}

function openCapsule() {
  if (!selectedCapsule.value || !isCapsuleReady(selectedCapsule.value)) return

  const index = capsules.value.findIndex(c => c.id === selectedCapsule.value.id)
  if (index !== -1) {
    capsules.value[index].opened = true
    capsules.value[index].openedAt = Date.now()
    saveCapsules()
    selectedCapsule.value = { ...capsules.value[index] }
  }
}

function backToList() {
  showDetail.value = false
  selectedCapsule.value = null
}
</script>
