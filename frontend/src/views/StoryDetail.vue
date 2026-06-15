<template>
  <div class="story-detail">
    <div class="container">
      <div class="back-bar">
        <router-link to="/" class="back-link">← 返回故事广场</router-link>
      </div>

      <div v-if="loading" class="loading card">正在加载故事...</div>

      <div v-else-if="!story" class="empty card">
        <div class="empty-icon">❓</div>
        <p>故事不存在或已被删除</p>
        <router-link to="/" class="btn-primary" style="margin-top: 16px; display: inline-block;">
          返回广场
        </router-link>
      </div>

      <template v-else>
        <header class="story-header card">
          <div class="header-top">
            <h1 class="story-title">{{ story.title }}</h1>
            <span
              :class="['tag', story.locked ? 'tag-success' : 'tag-warning']"
            >
              {{ story.locked ? '已完结' : '接龙中' }}
            </span>
          </div>
          <div v-if="story.locked && story.lockedReason" class="lock-reason">
            🔒 {{ story.lockedReason }}
          </div>
          <div class="story-stats">
            <div class="stat">
              <span class="stat-label">参与人数</span>
              <span class="stat-value">
                <strong>{{ story.participantCount }}</strong>
                <span class="stat-max">/ {{ story.maxParticipants }}</span>
              </span>
            </div>
            <div class="stat">
              <span class="stat-label">接龙段数</span>
              <span class="stat-value">
                <strong>{{ story.entryCount }}</strong> 段
              </span>
            </div>
            <div class="stat">
              <span class="stat-label">总字数</span>
              <span class="stat-value">
                <strong>{{ story.totalChars }}</strong>
                <span class="stat-max">/ {{ story.maxChars }}</span>
              </span>
            </div>
          </div>
          <div class="progress-section">
            <div class="progress-label">
              <span>创作进度</span>
              <span>{{ progressPct }}%</span>
            </div>
            <div class="progress-wrap-lg">
              <div
                class="progress-bar-fill"
                :style="{ width: progressPct + '%' }"
              ></div>
            </div>
          </div>
        </header>

        <section class="chat-section card">
          <h2 class="section-title">💬 接龙对话</h2>
          <div class="chat-list">
            <div
              v-for="(entry, idx) in story.entries"
              :key="entry.id"
              :class="['bubble-row', idx % 2 === 0 ? 'left' : 'right']"
            >
              <div class="avatar" :style="{ background: avatarColor(entry.author) }">
                {{ entry.author.slice(0, 1) }}
              </div>
              <div class="bubble-wrapper">
                <div class="bubble-meta">
                  <span class="bubble-author">{{ entry.author }}</span>
                  <span class="bubble-order">第 {{ entry.order }} 棒</span>
                  <span class="bubble-time">{{ formatTime(entry.createdAt) }}</span>
                </div>
                <div
                  :class="['bubble', idx % 2 === 0 ? 'bubble-left' : 'bubble-right']"
                >
                  <p>{{ entry.content }}</p>
                  <div class="bubble-footer">
                    <span class="char-count">{{ entry.content.length }} 字</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </section>

        <section v-if="!story.locked" class="inspiration-section card">
          <h2 class="section-title">💡 写作灵感</h2>
          <p class="inspiration-desc">卡住了？抽一张灵感卡，让思路流动起来</p>
          <div class="inspiration-cards">
            <div class="inspiration-card scene-card">
              <div class="card-header">
                <span class="card-icon">🏞️</span>
                <span class="card-label">场景</span>
              </div>
              <p class="card-content">{{ currentInspirations.scene }}</p>
              <button class="card-refresh" @click="refreshInspiration('scene')">
                🔄 换一个
              </button>
            </div>
            <div class="inspiration-card conflict-card">
              <div class="card-header">
                <span class="card-icon">⚔️</span>
                <span class="card-label">冲突</span>
              </div>
              <p class="card-content">{{ currentInspirations.conflict }}</p>
              <button class="card-refresh" @click="refreshInspiration('conflict')">
                🔄 换一个
              </button>
            </div>
            <div class="inspiration-card twist-card">
              <div class="card-header">
                <span class="card-icon">🎭</span>
                <span class="card-label">转折</span>
              </div>
              <p class="card-content">{{ currentInspirations.twist }}</p>
              <button class="card-refresh" @click="refreshInspiration('twist')">
                🔄 换一个
              </button>
            </div>
          </div>
          <div class="inspiration-action">
            <button class="btn-secondary" @click="refreshAllInspirations">
              🎲 全部重抽
            </button>
          </div>
        </section>

        <section v-if="!story.locked" class="write-section card">
          <h2 class="section-title">✏️ 参与续写</h2>
          <div class="form-group">
            <label>你的笔名</label>
            <input
              v-model="form.author"
              placeholder="请输入你的笔名..."
              maxlength="20"
            />
            <div class="hint">同一笔名只计为一位参与者</div>
          </div>
          <div class="form-group">
            <label>续写内容</label>
            <textarea
              v-model="form.content"
              placeholder="继续这个故事，让它更精彩..."
              rows="5"
              :maxlength="maxAllowedChars"
            ></textarea>
            <div class="hint-row">
              <span>
                {{ form.content.length }} 字
                <span v-if="form.content.length > maxAllowedChars" class="error-text">
                  （超出上限）
                </span>
              </span>
              <span>剩余可容纳 {{ remainingChars }} 字</span>
            </div>
          </div>
          <div v-if="submitError" class="error-text">{{ submitError }}</div>
          <button
            class="btn-primary"
            :disabled="submitting || !canSubmit"
            @click="handleSubmit"
          >
            {{ submitting ? '提交中...' : '发布续写' }}
          </button>
        </section>

        <section v-else class="locked-section card">
          <div class="locked-content">
            <div class="locked-icon">🎉</div>
            <h3>恭喜！这篇故事已创作完成</h3>
            <p class="locked-reason-detail">{{ story.lockedReason }}</p>
            <p class="locked-tip">
              共 <strong>{{ story.participantCount }}</strong> 位作者参与，
              累计 <strong>{{ story.entryCount }}</strong> 段、
              <strong>{{ story.totalChars }}</strong> 字。
            </p>
            <button class="btn-secondary" @click="scrollToTop">
              ↑ 从头阅读
            </button>
          </div>
        </section>
      </template>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch, nextTick } from 'vue'
import { useRoute } from 'vue-router'
import api from '../api.js'
import { formatTime } from '../utils.js'

const props = defineProps({
  id: { type: String, required: true }
})

const route = useRoute()
const story = ref(null)
const loading = ref(false)
const submitting = ref(false)
const submitError = ref('')
const form = ref({ author: '', content: '' })
const chatListRef = ref(null)

const inspirationPool = {
  scene: [
    '夜幕下的古老钟楼，钟声突然停在了第12下',
    '雾气弥漫的森林深处，一座发光的小木屋若隐若现',
    '暴雨将至的港口，一艘无人的帆船缓缓靠岸',
    '废弃的图书馆里，一本书自己翻开到了某一页',
    '深夜的地铁末班车上，出现了一个不存在的站点',
    '阳光明媚的午后，整条街的人突然同时停下了脚步',
    '雪山之巅的山洞里，回荡着不属于这个世界的歌声',
    '繁华都市的屋顶上，一个人正在独自放风筝',
    '老式照相馆的橱窗里，照片里的人眨了一下眼睛',
    '暴风雨中的灯塔，光束里似乎有人影在舞动',
    '秋天的枫叶林中，铺满落叶的小径上出现了一串脚印',
    '深夜的便利店，进来的顾客都带着同样的微笑',
    '沙漠中央的绿洲，水面倒映着另一个天空',
    '阁楼的旧箱子里，找到了一封写给未来的信',
    '雨夜的电话亭里，一部没接线的电话突然响了',
    '樱花飘落的校园，一个陌生的学生叫出了你的名字',
    '海底古城的废墟中，一颗珍珠还在微微发光',
    '山顶的观星台上，望远镜里看到了不该存在的东西',
    '老房子的地下室，有一扇从未被打开过的门',
    '春运的火车上，对面的乘客似乎知道你的一切'
  ],
  conflict: [
    '主角必须在两个挚爱之人中选择一个拯救',
    '一直信任的导师，竟是潜伏多年的敌人',
    '为了守护秘密，主角不得不伤害最好的朋友',
    '胜利就在眼前，但代价是失去所有记忆',
    '主角发现自己才是这场灾难的真正起因',
    '救人的唯一方法，是牺牲一个无辜的人',
    '真相大白之日，便是世界毁灭之时',
    '主角必须伪装成自己最痛恨的那种人',
    '苦苦追寻的答案，会让所有人都陷入绝望',
    '守护正义的代价，是永远不能再与亲人相见',
    '主角的超能力正在慢慢吞噬自己的生命',
    '最好的朋友站在了对立面，必须做出抉择',
    '为了未来，必须毁掉过去的一切',
    '主角发现自己一直活在别人设计的剧本里',
    '拯救世界的唯一方法，是让世界先毁灭一次',
    '信任的人偷走了最重要的东西，还留下了假线索',
    '主角必须在规定时间内找到解药，但线索都指向自己',
    '每使用一次力量，就会有一个陌生人因此死去',
    '真相就藏在记忆深处，但找回记忆就会失去现在的一切',
    '为了保护重要的人，必须让他/她恨自己'
  ],
  twist: [
    '看似柔弱的女孩，其实是最强的存在',
    '一直寻找的宝藏，其实就在主角自己身上',
    '敌人的真正目的，是为了保护主角',
    '所谓的预言，其实是有人故意编造的',
    '时光倒流后，主角发现一切都是自己造成的',
    '最不起眼的配角，才是整个故事的幕后推手',
    '主角以为自己在逃亡，其实是在被引导',
    '那封神秘的信，是未来的自己寄来的',
    '一直相伴的宠物，其实是被诅咒的人类',
    '所有的巧合，都是精心策划的必然',
    '传说中的恶魔，其实在守护着什么东西',
    '主角以为赢了，其实正中对方下怀',
    '消失的人，其实一直都在身边只是看不见',
    '古老的诅咒，本质上是一种保护机制',
    '反派的动机，比主角的行为还要正义',
    '那场事故不是意外，是未来的自己阻止了更糟的事',
    '一直戴在身上的信物，是打开另一个世界的钥匙',
    '梦境里发生的事，其实是另一个维度的真实',
    '主角以为自己是人类，其实并不是',
    '故事的结局，才是一切的开始'
  ]
}

const currentInspirations = ref({
  scene: '',
  conflict: '',
  twist: ''
})

function getRandomItem(arr) {
  return arr[Math.floor(Math.random() * arr.length)]
}

function refreshInspiration(type) {
  const pool = inspirationPool[type]
  let newItem = getRandomItem(pool)
  while (newItem === currentInspirations.value[type] && pool.length > 1) {
    newItem = getRandomItem(pool)
  }
  currentInspirations.value[type] = newItem
}

function refreshAllInspirations() {
  refreshInspiration('scene')
  refreshInspiration('conflict')
  refreshInspiration('twist')
}

const progressPct = computed(() => {
  if (!story.value) return 0
  const pct = Math.max(
    (story.value.participantCount / story.value.maxParticipants) * 100,
    (story.value.totalChars / story.value.maxChars) * 100
  )
  return Math.min(Math.round(pct), 100)
})

const remainingChars = computed(() => {
  if (!story.value) return 0
  return Math.max(0, story.value.maxChars - story.value.totalChars)
})

const maxAllowedChars = computed(() => Math.max(1, remainingChars.value))

const canSubmit = computed(() => {
  return (
    form.value.author.trim().length > 0 &&
    form.value.content.trim().length > 0 &&
    form.value.content.length <= maxAllowedChars.value
  )
})

const avatarColors = [
  '#6366f1', '#ec4899', '#10b981', '#f59e0b', '#3b82f6',
  '#8b5cf6', '#ef4444', '#14b8a6', '#f97316', '#06b6d4'
]

function avatarColor(name) {
  let hash = 0
  for (let i = 0; i < name.length; i++) {
    hash = (hash * 31 + name.charCodeAt(i)) >>> 0
  }
  return avatarColors[hash % avatarColors.length]
}

async function loadStory() {
  loading.value = true
  try {
    story.value = await api.getStory(props.id || route.params.id)
  } catch (e) {
    console.error(e)
    story.value = null
  } finally {
    loading.value = false
  }
}

async function handleSubmit() {
  submitError.value = ''
  if (!canSubmit.value) return
  submitting.value = true
  try {
    const updated = await api.addEntry(story.value.id, {
      author: form.value.author.trim(),
      content: form.value.content.trim()
    })
    story.value = updated
    form.value.content = ''
    await nextTick()
    scrollToBottom()
  } catch (e) {
    submitError.value = e.message
  } finally {
    submitting.value = false
  }
}

function scrollToBottom() {
  window.scrollTo({ top: document.body.scrollHeight, behavior: 'smooth' })
}

function scrollToTop() {
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

watch(() => route.params.id, loadStory)
onMounted(() => {
  loadStory()
  refreshAllInspirations()
})
</script>

<style scoped>
.back-bar {
  margin-bottom: 16px;
}

.back-link {
  font-size: 14px;
  color: var(--text-muted);
}

.back-link:hover {
  color: var(--primary);
}

.story-header {
  margin-bottom: 20px;
}

.header-top {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 16px;
  margin-bottom: 12px;
}

.story-title {
  font-size: 24px;
  font-weight: 700;
  line-height: 1.3;
}

.lock-reason {
  background: rgba(16, 185, 129, 0.1);
  border: 1px solid rgba(16, 185, 129, 0.25);
  color: var(--success);
  padding: 10px 14px;
  border-radius: var(--radius-sm);
  margin-bottom: 16px;
  font-size: 14px;
}

.story-stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
  margin-bottom: 20px;
}

.stat {
  text-align: center;
  padding: 12px;
  background: var(--surface-alt);
  border-radius: var(--radius-sm);
}

.stat-label {
  display: block;
  font-size: 12px;
  color: var(--text-muted);
  margin-bottom: 4px;
}

.stat-value {
  font-size: 18px;
  font-weight: 600;
}

.stat-value strong {
  color: var(--primary);
  font-size: 22px;
}

.stat-max {
  color: var(--text-light);
  font-size: 14px;
  font-weight: 400;
}

.progress-section {
  margin-top: 8px;
}

.progress-label {
  display: flex;
  justify-content: space-between;
  font-size: 13px;
  color: var(--text-muted);
  margin-bottom: 8px;
}

.progress-wrap-lg {
  height: 10px;
  background: var(--surface-alt);
  border-radius: 5px;
  overflow: hidden;
}

.progress-bar-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--primary), var(--accent));
  border-radius: 5px;
  transition: width 0.4s ease;
}

.section-title {
  font-size: 17px;
  margin-bottom: 20px;
  padding-bottom: 12px;
  border-bottom: 1px solid var(--border);
}

.chat-section {
  margin-bottom: 20px;
}

.chat-list {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.bubble-row {
  display: flex;
  gap: 12px;
  max-width: 100%;
}

.bubble-row.right {
  flex-direction: row-reverse;
}

.avatar {
  width: 42px;
  height: 42px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-weight: 600;
  font-size: 16px;
  flex-shrink: 0;
  box-shadow: var(--shadow-sm);
}

.bubble-wrapper {
  display: flex;
  flex-direction: column;
  max-width: calc(100% - 60px);
}

.bubble-row.right .bubble-wrapper {
  align-items: flex-end;
}

.bubble-meta {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 6px;
  font-size: 12px;
  color: var(--text-muted);
}

.bubble-author {
  font-weight: 600;
  color: var(--text);
}

.bubble-order {
  background: var(--surface-alt);
  padding: 1px 8px;
  border-radius: 999px;
  color: var(--text-muted);
  font-size: 11px;
}

.bubble {
  padding: 14px 18px;
  border-radius: 16px;
  line-height: 1.8;
  box-shadow: var(--shadow-sm);
  position: relative;
}

.bubble p {
  white-space: pre-wrap;
  word-break: break-word;
  font-size: 15px;
}

.bubble-left {
  background: var(--surface-alt);
  border-top-left-radius: 4px;
  color: var(--text);
}

.bubble-right {
  background: linear-gradient(135deg, var(--primary) 0%, var(--accent) 100%);
  color: white;
  border-top-right-radius: 4px;
}

.bubble-right .char-count {
  color: rgba(255, 255, 255, 0.7);
}

.bubble-footer {
  margin-top: 8px;
  padding-top: 8px;
  border-top: 1px dashed rgba(100, 116, 139, 0.2);
  display: flex;
  justify-content: flex-end;
}

.char-count {
  font-size: 11px;
  color: var(--text-light);
}

.write-section {
  margin-bottom: 20px;
}

.hint-row {
  display: flex;
  justify-content: space-between;
  font-size: 12px;
  color: var(--text-muted);
  margin-top: 4px;
}

.locked-section {
  background: linear-gradient(135deg, #f0fdf4 0%, #ecfeff 100%);
  border-color: #bbf7d0;
}

.locked-content {
  text-align: center;
  padding: 20px 10px;
}

.locked-icon {
  font-size: 48px;
  margin-bottom: 12px;
}

.locked-content h3 {
  font-size: 20px;
  margin-bottom: 8px;
  color: var(--success);
}

.locked-reason-detail {
  color: var(--text-muted);
  margin-bottom: 12px;
  font-size: 14px;
}

.locked-tip {
  margin-bottom: 20px;
  color: var(--text);
}

.locked-tip strong {
  color: var(--primary);
}

.inspiration-section {
  margin-bottom: 20px;
}

.inspiration-desc {
  color: var(--text-muted);
  font-size: 13px;
  margin-bottom: 16px;
}

.inspiration-cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
  margin-bottom: 16px;
}

.inspiration-card {
  background: var(--surface-alt);
  border-radius: var(--radius-sm);
  padding: 16px;
  display: flex;
  flex-direction: column;
  min-height: 180px;
  border: 1px solid var(--border);
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.inspiration-card:hover {
  transform: translateY(-2px);
  box-shadow: var(--shadow);
}

.card-header {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 12px;
}

.card-icon {
  font-size: 22px;
}

.card-label {
  font-weight: 600;
  font-size: 15px;
  color: var(--text);
}

.card-content {
  flex: 1;
  font-size: 14px;
  line-height: 1.7;
  color: var(--text);
  margin-bottom: 12px;
}

.card-refresh {
  background: var(--surface);
  border: 1px solid var(--border);
  color: var(--text-muted);
  padding: 6px 12px;
  font-size: 12px;
  border-radius: var(--radius-sm);
  align-self: flex-start;
  transition: all 0.2s ease;
}

.card-refresh:hover {
  color: var(--primary);
  border-color: var(--primary);
  background: rgba(99, 102, 241, 0.05);
}

.scene-card {
  background: linear-gradient(135deg, #ecfeff 0%, #f0f9ff 100%);
  border-color: #a5f3fc;
}

.conflict-card {
  background: linear-gradient(135deg, #fef2f2 0%, #fff7ed 100%);
  border-color: #fecaca;
}

.twist-card {
  background: linear-gradient(135deg, #faf5ff 0%, #fdf4ff 100%);
  border-color: #e9d5ff;
}

.inspiration-action {
  text-align: center;
}

@media (max-width: 640px) {
  .story-stats {
    grid-template-columns: 1fr;
  }
  .inspiration-cards {
    grid-template-columns: 1fr;
  }
  .inspiration-card {
    min-height: auto;
  }
  .bubble-row {
    gap: 8px;
  }
  .avatar {
    width: 36px;
    height: 36px;
    font-size: 14px;
  }
  .bubble-wrapper {
    max-width: calc(100% - 48px);
  }
}
</style>
