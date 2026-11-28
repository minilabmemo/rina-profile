<template>
  <div class="lab-page manrope-font" data-bs-theme="sunny">
    <header class="lab-header">
      <nav class="navbar p-0" aria-label="Primary">
        <div class="w-100 d-flex justify-content-between align-items-center flex-wrap gap-3">
          <a class="navbar-brand m-0 py-1" href="/">
            <div class="d-flex align-items-center gap-2">
              <i class="bi bi-journal-richtext brand-icon" aria-hidden="true"></i>
              <span class="brand-title serif-font fw-bold fst-italic">Rina's Lab.</span>
            </div>
          </a>
          <ul class="navbar-nav d-flex flex-row flex-wrap gap-2 gap-sm-3 mb-0">
            <li class="nav-item">
              <a class="button-3d" href="#about">about</a>
            </li>
            <li class="nav-item">
              <a class="button-3d" href="#skills">skills</a>
            </li>
            <li class="nav-item">
              <a class="button-3d" href="#training">Training</a>
            </li>
            <li class="nav-item">
              <a class="button-3d" href="#works">works</a>
            </li>
          </ul>
        </div>
      </nav>
    </header>

    <section class="lab-section lab-section--first" id="about">
      <transition name="slide-left">
        <div v-if="showContent">
          <h2 class="section-title serif-font">About Me</h2>
          <div class="section-accent"></div>

          <div class="outline-border item about-card mt-3">
            <div class="about-avatar">
              <TypingEffect />
              <CircleImage src="https://avatars.githubusercontent.com/u/112948083?v=4" />
            </div>

            <div class="about-info">
              <div class="about-heading">
                <h1 class="about-name serif-font">Rina Huang</h1>
                <span class="about-location">
                  <i class="bi bi-geo-alt-fill" aria-hidden="true"></i>
                  <span>Taiwan</span>
                </span>
              </div>

              <p class="about-bio">
                擁有豐富的後端開發經驗，具備全端網頁開發與架設部署能力；目前經營 AI 技術分享部落格，持續實踐網站架構、SEO 與 AI 輔助開發。
              </p>

              <div class="about-links mono-font">
                <a
                  href="https://github.com/minilabmemo"
                  class="about-link-chip"
                  target="_blank"
                  rel="noopener noreferrer"
                >
                  <i class="bi bi-github" aria-hidden="true"></i>
                  <span>GitHub · minilabmemo</span>
                </a>
                <!-- <a
                  href="https://minilabmemo.github.io/memo-code-blog/"
                  class="about-link-chip"
                  target="_blank"
                  rel="noopener noreferrer"
                >
                  <i class="bi bi-journal-text" aria-hidden="true"></i>
                  <span>Memo · 前後端開發雜記</span>
                </a> -->
                <a
                  href="https://www.instagram.com/minilabmemo/"
                  class="about-link-chip"
                  target="_blank"
                  rel="noopener noreferrer"
                >
                  <i class="bi bi-instagram" aria-hidden="true"></i>
                  <span>Instagram · 小研究式 minilabmemo</span>
                </a>
              </div>
            </div>
          </div>
        </div>
      </transition>
    </section>

    <section class="lab-section" id="skills">
      <transition name="slide-right">
        <div v-if="showContent">
          <h2 class="section-title serif-font">Skills</h2>
          <div class="section-accent"></div>

          <div class="row g-3 mt-3">
            <div class="col-12 col-sm-6 col-lg-3">
              <div class="outline-border item skill-stack-card h-100">
                <div class="skill-stack-header">
                  <img class="skill-cat-icon" src="@/assets/icons/icon_be.svg" alt="Backend" />
                  <h3 class="skill-cat-title">Backend</h3>
                </div>
                <div class="skill-icons-row">
                  <div class="skill-badge my-tooltip">
                    <img class="icon-image" src="@/assets/images/img_go.png" alt="Golang" />
                    <span class="tooltiptext">Golang</span>
                  </div>
                  <div class="skill-badge my-tooltip">
                    <img class="icon-image" src="@/assets/images/img_mongo.png" alt="MongoDB" />
                    <span class="tooltiptext">Mongo</span>
                  </div>
                  <div class="skill-badge my-tooltip">
                    <img class="icon-image" src="@/assets/images/img_vi.png" alt="Vi" />
                    <span class="tooltiptext">Vi</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="col-12 col-sm-6 col-lg-3">
              <div class="outline-border item skill-stack-card h-100">
                <div class="skill-stack-header">
                  <img class="skill-cat-icon" src="@/assets/icons/icon_fe.svg" alt="Frontend" />
                  <h3 class="skill-cat-title">Frontend</h3>
                </div>
                <div class="skill-icons-row">
                  <div class="skill-badge my-tooltip">
                    <img class="icon-image" src="@/assets/images/img_js.png" alt="JavaScript" />
                    <span class="tooltiptext">JavaScript</span>
                  </div>
                  <div class="skill-badge my-tooltip">
                    <img class="icon-image" src="@/assets/images/img_react.png" alt="React" />
                    <span class="tooltiptext">React</span>
                  </div>
                  <div class="skill-badge my-tooltip">
                    <img class="icon-image" src="@/assets/images/img_vue.png" alt="Vue" />
                    <span class="tooltiptext">Vue</span>
                  </div>
                  <div class="skill-badge my-tooltip">
                    <img class="icon-image" src="@/assets/images/img_tw.png" alt="Tailwind CSS" />
                    <span class="tooltiptext">Tailwind CSS</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="col-12 col-sm-6 col-lg-3">
              <div class="outline-border item skill-stack-card h-100">
                <div class="skill-stack-header">
                  <img class="skill-cat-icon" src="@/assets/icons/icon_devops.svg" alt="DevOps" />
                  <h3 class="skill-cat-title">DevOps</h3>
                </div>
                <div class="skill-icons-row">
                  <div class="skill-badge my-tooltip">
                    <img class="icon-image" src="@/assets/images/img_docker.png" alt="Docker" />
                    <span class="tooltiptext">Docker</span>
                  </div>
                  <div class="skill-badge my-tooltip">
                    <img class="icon-image" src="@/assets/images/img_k8s.png" alt="Kubernetes" />
                    <span class="tooltiptext">Kubernetes</span>
                  </div>
                  <div class="skill-badge my-tooltip">
                    <img class="icon-image" src="@/assets/images/img_grafana.png" alt="Grafana" />
                    <span class="tooltiptext">Grafana</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="col-12 col-sm-6 col-lg-3">
              <div class="outline-border item skill-stack-card h-100">
                <div class="skill-stack-header">
                  <img
                    class="skill-cat-icon"
                    src="@/assets/icons/icon_tools.svg"
                    alt="Platform and Tools"
                  />
                  <h3 class="skill-cat-title">Platform / Tools</h3>
                </div>
                <div class="skill-icons-row">
                  <div class="skill-badge my-tooltip">
                    <img class="icon-image" src="@/assets/images/img_git.png" alt="Git" />
                    <span class="tooltiptext">Git</span>
                  </div>
                  <div class="skill-badge my-tooltip">
                    <img class="icon-image" src="@/assets/images/img_postman.png" alt="Postman" />
                    <span class="tooltiptext">Postman</span>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <div class="row g-3 mt-1">
            <div class="col-12 col-md-4">
              <div class="outline-border item skill-detail-card h-100">
                <h3 class="skill-detail-title">後端技術</h3>
                <p class="skill-detail-subtitle">Backend Development</p>
                <ul class="skill-detail-list">
                  <li>RESTful API 與多種 OT 通訊協定</li>
                  <li>Golang 後端開發</li>
                  <li>SQL / NoSQL 資料庫操作與管理</li>
                  <li>Docker / Kubernetes 容器化部署</li>
                  <li>Git 版本控管與協作流程</li>
                  <li>Java OCJP 程式設計證照</li>
                </ul>
              </div>
            </div>

            <div class="col-12 col-md-4">
              <div class="outline-border item skill-detail-card h-100">
                <h3 class="skill-detail-title">前端技術</h3>
                <p class="skill-detail-subtitle">Frontend Development</p>
                <ul class="skill-detail-list">
                  <li>HTML / CSS / JS 響應式切版</li>
                  <li>ESLint / Prettier 程式碼品質維護</li>
                  <li>React / Vue 前端框架開發</li>
                  <li>Tailwind CSS / Bootstrap 樣式開發</li>
                  <li>Playwright / Vitest 自動化測試</li>
                </ul>
              </div>
            </div>

            <div class="col-12 col-md-4">
              <div class="outline-border item skill-detail-card h-100">
                <h3 class="skill-detail-title">持續學習</h3>
                <p class="skill-detail-subtitle">Continuous Learning</p>
                <ul class="skill-detail-list">
                  <li>各種 AI Coding 工具</li>
                  <li>Nuxt SSR / SSG 網站架構</li>
                  <li>Technical SEO 與搜尋引擎優化</li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </transition>
    </section>

    <section class="lab-section" id="training">
      <transition name="slide-left">
        <div v-if="showContent">
          <h2 class="section-title serif-font">Training &amp; Certification</h2>
          <div class="section-accent"></div>

          <div class="row g-3 mt-3">
            <div class="col-12 col-md-6">
              <div class="outline-border item training-card h-100">
                <div class="training-icon-wrap">
                  <img class="training-icon" src="@/assets/icons/icon_tools.svg" alt="Google AI 培訓計畫" />
                </div>
                <div class="training-body">
                  <h3 class="training-title">Google AI 培訓計畫</h3>
                  <p class="training-summary">獲得超過 30 個課程徽章</p>
                  <ul class="training-list">
                    <li>2025 Google Cloud AI 培訓計畫</li>
                    <li>2024 生成式 AI 培訓計劃</li>
                  </ul>
                  <a
                    href="https://www.credly.com/users/minilab-memo/badges#credly"
                    class="training-link"
                    target="_blank"
                    rel="noopener noreferrer"
                  >
                    <i class="bi bi-award-fill" aria-hidden="true"></i>
                    <span>查看徽章與課程</span>
                    <i class="bi bi-arrow-up-right" aria-hidden="true"></i>
                  </a>
                </div>
              </div>
            </div>

            <div class="col-12 col-md-6">
              <div class="outline-border item training-card h-100">
                <div class="training-icon-wrap">
                  <img class="training-icon" src="@/assets/icons/icon_fe.svg" alt="前端培訓課程" />
                </div>
                <div class="training-body">
                  <h3 class="training-title">前端培訓課程</h3>
                  <p class="training-summary">完成六角學院 The F2E 前端課程</p>
                  <ul class="training-list">
                    <li>2024 六角學院 Vue 3 實戰影音課程 + 程式勇者村</li>
                    <li>2023 The F2E 前端 &amp; UI 修煉精神時光屋 金級徽章</li>
                  </ul>
                  <a
                    href="https://2023.thef2e.com/users/12062117482778778495?week=1"
                    class="training-link"
                    target="_blank"
                    rel="noopener noreferrer"
                  >
                    <i class="bi bi-award-fill" aria-hidden="true"></i>
                    <span>查看 F2E 作品成果</span>
                    <i class="bi bi-arrow-up-right" aria-hidden="true"></i>
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </transition>
    </section>

    <section class="lab-section" id="works">
      <transition name="slide-left">
        <div v-if="showContent">
          <h2 class="section-title serif-font">Works</h2>
          <div class="section-accent"></div>

          <div class="tag-filter mt-3 mb-3">
            <div class="d-flex flex-wrap gap-2 justify-content-start align-items-center">
              <i class="bi bi-funnel filter-icon" aria-hidden="true"></i>
              <button
                v-for="tag in allTags"
                :key="tag"
                type="button"
                @click="toggleTag(tag)"
                :aria-pressed="selectedTag === tag"
                :class="['tag-filter-btn', { active: selectedTag === tag }]"
              >
                {{ tag }}
              </button>
            </div>
          </div>

          <div class="works-grid">
            <WorkItem v-for="(item, i) in filteredWorks" :key="i" :item="item" />
          </div>
        </div>
      </transition>
    </section>
  </div>
</template>

<script setup lang="ts">
import CircleImage from '@/components/Lab/CircleImage.vue'
import WorkItem from '@/components/Lab/WorkItem.vue'
import { works } from '@/utils/config/works'
import TypingEffect from '@/components/Lab/TypingEffect.vue'
import { ref, onMounted, computed } from 'vue'

const showContent = ref(false)
const selectedTag = ref('')

// 獲取所有唯一標籤
const allTags = computed(() => {
  const tags = new Set<string>()
  works.forEach((work) => {
    if (!work.isHide) {
      work.tags.forEach((tag) => tags.add(tag))
    }
  })
  return Array.from(tags).sort()
})

// 篩選後的作品
const filteredWorks = computed(() => {
  if (!selectedTag.value) {
    return works.filter((work) => !work.isHide)
  }
  return works.filter((work) => !work.isHide && work.tags.includes(selectedTag.value))
})

// 切換標籤篩選
const toggleTag = (tag: string) => {
  selectedTag.value = selectedTag.value === tag ? '' : tag
}

onMounted(() => {
  setTimeout(() => {
    showContent.value = true
  }, 500)
})
</script>

<style lang="css" scoped>
.lab-page {
  --lab-ink: #2f2928;
  --lab-ink-muted: #5e5350;
  --lab-ink-subtle: #756865;
  --lab-accent: #c46843;
  --lab-accent-dark: #a9522f;
  --lab-accent-soft: #f9ede5;
  --lab-surface: #fffdfb;
  --lab-surface-warm: #faf4ef;
  --lab-border: #dfd0c6;
  --lab-border-strong: #c4aa9b;

  max-width: 1000px;
  margin-inline: auto;
  padding: 0.25rem 1.25rem 3.5rem;
  color: var(--lab-ink);
  line-height: 1.6;
}

.lab-header {
  position: sticky;
  top: 0;
  z-index: 10;
  background: rgba(255, 255, 255, 0.92);
  backdrop-filter: blur(8px);
  padding: 0.875rem 0;
  border-bottom: 1px solid var(--lab-border);
}

.brand-icon {
  font-size: 1.5rem;
  color: var(--lab-accent);
}

.brand-title {
  font-size: clamp(1.375rem, 1.2rem + 0.6vw, 1.625rem);
  color: var(--lab-ink);
  line-height: 1.2;
}

.lab-section {
  margin-block: 2.75rem;
  scroll-margin-top: 5.5rem;
}

.lab-section--first {
  margin-top: 1.5rem;
}

.section-title {
  font-size: clamp(1.5rem, 1.3rem + 0.6vw, 1.875rem);
  font-weight: 700;
  color: var(--lab-ink);
  text-wrap: balance;
  margin: 0;
  line-height: 1.25;
}

.section-accent {
  height: 3px;
  width: 48px;
  border-radius: 999px;
  background: var(--lab-accent);
  margin-top: 0.5rem;
}

.outline-border {
  background: var(--lab-surface);
  border: 1px solid var(--lab-border);
  border-radius: 0.75rem;
}

.item {
  transition:
    transform 0.2s ease,
    box-shadow 0.2s ease,
    border-color 0.2s ease;
}

.item:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 24px rgba(78, 52, 46, 0.08);
  border-color: var(--lab-border-strong);
}

/* About Me 橫幅卡片 */
.about-card {
  display: grid;
  grid-template-columns: 200px minmax(0, 1fr);
  gap: 1.5rem 2.25rem;
  align-items: center;
  padding: 1.5rem 2rem;
}

.about-avatar {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.about-avatar :deep(.circle-mask) {
  width: 140px;
  height: 140px;
  border: 3px solid var(--lab-surface-warm);
  box-shadow: 0 8px 20px rgba(78, 52, 46, 0.12);
}

.about-avatar :deep(.dialogue-box) {
  margin-bottom: 0.85rem;
  background-color: var(--lab-surface-warm);
  border-color: var(--lab-border-strong);
  color: var(--lab-ink);
  font-size: 0.8125rem;
  line-height: 1.4;
}

.about-avatar :deep(.dialogue-box::after) {
  border-top-color: var(--lab-surface-warm);
}

.about-avatar :deep(.dialogue-box::before) {
  border-top-color: var(--lab-border-strong);
}

.about-info {
  min-width: 0;
}

.about-heading {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  gap: 0.45rem 0.875rem;
}

.about-name {
  font-size: clamp(1.625rem, 1.4rem + 0.8vw, 2rem);
  font-weight: 700;
  color: var(--lab-ink);
  margin: 0;
  line-height: 1.2;
}

.about-location {
  display: inline-flex;
  align-items: center;
  gap: 0.25rem;
  font-size: 0.9375rem;
  color: var(--lab-ink-subtle);
}

.about-location i {
  color: var(--lab-accent);
}

.about-bio {
  font-size: 0.975rem;
  line-height: 1.8;
  color: var(--lab-ink-muted);
  max-width: 56ch;
  text-wrap: pretty;
  margin: 0.75rem 0 1.25rem;
}

.about-links {
  display: flex;
  flex-wrap: wrap;
  gap: 0.625rem;
}

.about-link-chip {
  display: inline-flex;
  align-items: center;
  gap: 0.45rem;
  padding: 0.45rem 0.8rem;
  border-radius: 0.5rem;
  background: var(--lab-surface-warm);
  border: 1px solid var(--lab-border);
  color: var(--lab-ink);
  font-size: 0.84rem;
  line-height: 1.4;
  text-decoration: none;
  overflow-wrap: anywhere;
  transition:
    background-color 0.2s ease,
    border-color 0.2s ease,
    color 0.2s ease;
}

.about-link-chip i {
  color: var(--lab-accent-dark);
  flex-shrink: 0;
}

.about-link-chip:hover {
  background: var(--lab-accent-soft);
  border-color: var(--lab-accent);
  color: var(--lab-accent-dark);
}

/* Skills 上排堆疊卡 */
.skill-stack-card {
  padding: 1.125rem 1.25rem;
  display: flex;
  flex-direction: column;
  gap: 0.875rem;
}

.skill-stack-header {
  display: flex;
  align-items: center;
  gap: 0.55rem;
  padding-bottom: 0.625rem;
  border-bottom: 1px solid var(--lab-border);
}

.skill-cat-icon {
  width: 1.5rem;
  height: 1.5rem;
  flex-shrink: 0;
}

.skill-cat-title {
  margin: 0;
  font-size: 0.8125rem;
  font-weight: 700;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--lab-ink-subtle);
  line-height: 1.3;
}

.skill-icons-row {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.5rem;
}

.skill-badge {
  width: 2.125rem;
  height: 2.125rem;
  flex-shrink: 0;
}

.icon-image {
  object-fit: contain;
  aspect-ratio: 1 / 1;
  width: 100%;
  height: auto;
  display: block;
}

/* Skills 下排說明卡 */
.skill-detail-card {
  padding: 1.375rem 1.25rem;
}

.skill-detail-title {
  font-size: 1rem;
  font-weight: 700;
  color: var(--lab-ink);
  margin: 0;
  line-height: 1.4;
}

.skill-detail-subtitle {
  font-size: 0.78rem;
  color: var(--lab-ink-subtle);
  margin: 0.15rem 0 0.875rem;
  line-height: 1.4;
}

.skill-detail-list {
  margin: 0;
  padding-left: 1.125rem;
  font-weight: 400;
  font-size: 0.9rem;
  line-height: 1.7;
  color: var(--lab-ink-muted);
}

.skill-detail-list li + li {
  margin-top: 0.35rem;
}

.skill-detail-list li::marker {
  color: var(--lab-accent);
}

/* Training & Certification */
.training-card {
  padding: 1.5rem;
  display: flex;
  align-items: flex-start;
  gap: 1rem;
}

.training-icon-wrap {
  width: 2.25rem;
  height: 2.25rem;
  padding: 0.375rem;
  border-radius: 0.5rem;
  background: var(--lab-surface-warm);
  border: 1px solid var(--lab-border);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.training-icon {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.training-body {
  flex: 1;
  min-width: 0;
  height: 100%;
  display: flex;
  flex-direction: column;
}

.training-title {
  font-size: 1.0625rem;
  font-weight: 700;
  color: var(--lab-ink);
  margin: 0 0 0.3rem;
  line-height: 1.4;
}

.training-summary {
  font-size: 0.9375rem;
  color: var(--lab-ink-muted);
  margin: 0 0 0.625rem;
  line-height: 1.6;
}

.training-list {
  margin: 0 0 1rem;
  padding-left: 1.125rem;
  font-size: 0.875rem;
  line-height: 1.65;
  color: var(--lab-ink-muted);
}

.training-list li + li {
  margin-top: 0.25rem;
}

.training-list li::marker {
  color: var(--lab-accent);
}

.training-link {
  margin-top: auto;
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  align-self: flex-start;
  color: var(--lab-accent-dark);
  font-size: 0.875rem;
  font-weight: 600;
  text-decoration: none;
  line-height: 1.4;
  transition: color 0.2s ease;
}

.training-link:hover {
  color: var(--lab-ink);
  text-decoration: underline;
  text-underline-offset: 0.2em;
}

/* Tooltip */
.my-tooltip {
  position: relative;
  display: inline-block;
}

.my-tooltip .tooltiptext {
  visibility: hidden;
  opacity: 0;
  background-color: var(--lab-ink);
  color: #fff;
  text-align: center;
  border-radius: 0.375rem;
  padding: 0.25rem 0.55rem;
  font-size: 0.75rem;
  line-height: 1.3;
  white-space: nowrap;
  position: absolute;
  z-index: 10;
  bottom: 125%;
  left: 50%;
  transform: translateX(-50%);
  pointer-events: none;
  transition:
    opacity 0.2s ease,
    visibility 0.2s ease;
}

.my-tooltip .tooltiptext::after {
  content: '';
  position: absolute;
  top: 100%;
  left: 50%;
  transform: translateX(-50%);
  border-width: 5px;
  border-style: solid;
  border-color: var(--lab-ink) transparent transparent transparent;
}

.my-tooltip:hover .tooltiptext {
  visibility: visible;
  opacity: 1;
}

/* 3D 導覽按鈕 */
.button-3d {
  position: relative;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  text-decoration: none;
  font-weight: 700;
  font-size: 0.8125rem;
  line-height: 1.2;
  color: var(--lab-ink);
  font-family: 'Times New Roman', Times, serif;
  letter-spacing: 0.02em;
  text-transform: uppercase;
  padding: 0.45em 0.9em;
  background: var(--lab-surface-warm);
  border: 1.5px solid #9d7f6f;
  border-radius: 0.6em;
  transform-style: preserve-3d;
  transition:
    transform 150ms cubic-bezier(0, 0, 0.58, 1),
    background-color 150ms cubic-bezier(0, 0, 0.58, 1);
}

.button-3d::before {
  position: absolute;
  content: '';
  width: 100%;
  height: 100%;
  top: 0;
  left: 0;
  background: #f0d7ba;
  border-radius: inherit;
  box-shadow: 0 0 0 1.5px #9d7f6f;
  transform: translate3d(0, 0.35em, -1em);
  transition:
    transform 150ms cubic-bezier(0, 0, 0.58, 1),
    background-color 150ms cubic-bezier(0, 0, 0.58, 1);
}

.button-3d:hover {
  background: #fdf0e4;
  transform: translateY(0.15em);
}

.button-3d:hover::before {
  background: #e9c9a6;
  transform: translate3d(0, 0.2em, -1em);
}

.button-3d:active {
  background: #f6e1ca;
  transform: translateY(0.35em);
}

.button-3d:active::before {
  transform: translate3d(0, 0, -1em);
}

/* 標籤篩選器 */
.tag-filter {
  position: relative;
}

.filter-icon {
  font-size: 1rem;
  color: var(--lab-ink-subtle);
  margin-right: 0.25rem;
  flex-shrink: 0;
}

.tag-filter-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 2rem;
  padding: 0.3rem 0.85rem;
  font-size: 0.8125rem;
  font-weight: 500;
  line-height: 1.3;
  color: var(--lab-ink-muted);
  background: var(--lab-surface-warm);
  border: 1px solid var(--lab-border);
  border-radius: 999px;
  cursor: pointer;
  transition:
    color 0.2s ease,
    background-color 0.2s ease,
    border-color 0.2s ease,
    transform 0.2s ease;
  text-transform: capitalize;
}

.tag-filter-btn:hover {
  color: var(--lab-accent-dark);
  border-color: var(--lab-accent);
  background: var(--lab-accent-soft);
  transform: translateY(-1px);
}

.tag-filter-btn.active {
  color: #fff;
  background: var(--lab-accent-dark);
  border-color: var(--lab-accent-dark);
}

.tag-filter-btn.active:hover {
  color: #fff;
  background: var(--lab-accent-dark);
  border-color: var(--lab-accent-dark);
}

/* Works 網格與卡片等高微調 */
.works-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(min(100%, 285px), 1fr));
  gap: 2.25rem 1.5rem;
  align-items: stretch;
}

.works-grid :deep(.card-container) {
  height: 100%;
}

.works-grid :deep(.work-item) {
  margin: 0 !important;
  height: 100%;
  background-color: var(--lab-surface);
  border-color: var(--lab-border-strong);
  box-shadow: 0 8px 20px rgba(78, 52, 46, 0.08);
}

.works-grid :deep(.card::before) {
  background: #f3d9bc;
  box-shadow: 0 0 0 2px var(--lab-border-strong);
}

.works-grid :deep(.project-content) {
  flex: 1;
}

.works-grid :deep(.project-actions) {
  margin-top: auto;
}

/* 鍵盤焦點提示 */
.button-3d:focus-visible,
.about-link-chip:focus-visible,
.training-link:focus-visible,
.tag-filter-btn:focus-visible {
  outline: 2px solid var(--lab-accent-dark);
  outline-offset: 2px;
}

/* 字體與進場過場 */
.serif-font {
  font-family: 'Times New Roman', Times, serif;
  letter-spacing: -0.02em;
}

.mono-font {
  font-family: 'Consolas', 'Monaco', 'Courier New', monospace;
  letter-spacing: 0;
}

.slide-left-enter-active,
.slide-left-leave-active,
.slide-right-enter-active,
.slide-right-leave-active {
  transition: transform 0.5s ease;
}

.slide-left-enter-from,
.slide-left-leave-to {
  transform: translateX(-100%);
}

.slide-right-enter-from,
.slide-right-leave-to {
  transform: translateX(100%);
}

@media (max-width: 767.98px) {
  .lab-page {
    padding: 0.25rem 1rem 2.5rem;
  }

  .lab-section {
    margin-block: 2.25rem;
  }

  .about-card {
    grid-template-columns: 1fr;
    padding: 1.5rem 1.25rem;
    text-align: center;
  }

  .about-heading,
  .about-links {
    justify-content: center;
  }

  .about-bio {
    margin-inline: auto;
  }

  .training-card {
    padding: 1.25rem;
  }
}

@media (prefers-reduced-motion: reduce) {
  .item,
  .button-3d,
  .button-3d::before,
  .tag-filter-btn,
  .about-link-chip,
  .slide-left-enter-active,
  .slide-left-leave-active,
  .slide-right-enter-active,
  .slide-right-leave-active {
    transition: none;
  }

  .item:hover,
  .tag-filter-btn:hover,
  .button-3d:hover,
  .button-3d:active {
    transform: none;
  }
}

@media (forced-colors: active) {
  .outline-border,
  .about-link-chip,
  .tag-filter-btn,
  .button-3d {
    border: 1px solid CanvasText;
  }

  .section-accent {
    background: CanvasText;
  }

  .tag-filter-btn.active {
    background: Highlight;
    color: HighlightText;
    border-color: Highlight;
  }
}
</style>
