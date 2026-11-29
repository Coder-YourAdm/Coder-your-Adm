<script setup>
import { computed, ref } from 'vue'
import { RouterLink, useRouter } from 'vue-router'
import { getAllPoems } from '@/api/poems'

const router = useRouter()
const poems = getAllPoems()

// ---- 朝代主题配色（仿古地图的淡雅分色，低饱和以配水墨背景）----
const DYNASTY_COLORS = {
  '全部':    { land: '#e7ecdf', deep: '#cdd8c6', accent: '#5a7a63' },
  '先秦':    { land: '#ece7d8', deep: '#d8cfb7', accent: '#8a7c55' },
  '汉':      { land: '#e9e4d4', deep: '#d4c9ad', accent: '#8a7449' },
  '三国':    { land: '#e3e8e6', deep: '#c6d3cf', accent: '#4f756e' },
  '西晋':    { land: '#e6e9df', deep: '#ccd7c4', accent: '#617a54' },
  '东晋':    { land: '#e2ebe4', deep: '#c5d8c8', accent: '#4e7a5c' },
  '南朝':    { land: '#e6ece1', deep: '#cbd9c0', accent: '#5c7a4b' },
  '北朝':    { land: '#ece5df', deep: '#d9c9bd', accent: '#8a6a55' },
  '隋':      { land: '#e8e6d6', deep: '#d2cdb0', accent: '#7a7547' },
  '唐':      { land: '#efe6d3', deep: '#ddcba8', accent: '#8a6f3c' },
  '五代':    { land: '#e8e5e0', deep: '#d0c9c1', accent: '#756a5e' },
  '宋':      { land: '#e4ebe6', deep: '#c5d6c9', accent: '#4c7660' },
  '元':      { land: '#e8e4ec', deep: '#cec6d9', accent: '#6d5e83' },
  '明':      { land: '#ece3d8', deep: '#d7c3ad', accent: '#8a6547' },
  '清':      { land: '#e6e0e6', deep: '#cbbecb', accent: '#725b72' },
}
const palette = computed(() => DYNASTY_COLORS[selectedDynasty.value] || DYNASTY_COLORS['全部'])

// ---- 筛选 ----
const selectedDynasty = ref('全部')
const selectedTheme = ref('全部')
const searchQuery = ref('')

const dynasties = computed(() =>
  ['全部', ...new Set(poems.map((p) => p.dynasty).filter(Boolean))]
    .sort((a, b) => (a === '全部' ? -1 : b === '全部' ? 1 : a.localeCompare(b, 'zh-Hans-CN'))),
)
const themes = computed(() =>
  ['全部', ...new Set(poems.map((p) => p.theme).filter(Boolean))]
    .sort((a, b) => (a === '全部' ? -1 : b === '全部' ? 1 : a.localeCompare(b, 'zh-Hans-CN'))),
)

function hasLocation(poem) {
  const l = poem.location
  return l && Number.isFinite(Number(l.latitude)) && Number.isFinite(Number(l.longitude))
}

const filteredPoems = computed(() => {
  const kw = searchQuery.value.trim()
  return poems.filter((p) => {
    if (!hasLocation(p)) return false
    if (selectedDynasty.value !== '全部' && p.dynasty !== selectedDynasty.value) return false
    if (selectedTheme.value !== '全部' && p.theme !== selectedTheme.value) return false
    if (kw && !(`${p.title}${p.author}${p.location.ancientName || ''}${p.location.modernName || ''}`.includes(kw))) return false
    return true
  })
})

// ---- 地点聚类：same ancientName+modernName 合并成一个点位 ----
const placeGroups = computed(() => {
  const map = new Map()
  for (const p of filteredPoems.value) {
    const l = p.location
    const key = `${l.ancientName || ''}|${l.modernName || ''}`
    if (!map.has(key)) {
      map.set(key, {
        key,
        ancientName: l.ancientName || l.modernName,
        modernName: l.modernName || '',
        latitude: Number(l.latitude),
        longitude: Number(l.longitude),
        poems: [],
      })
    }
    map.get(key).poems.push(p)
  }
  return [...map.values()]
})

// 经纬度 -> SVG 坐标（中国范围近似线性投影）
function project(lat, lng) {
  return {
    x: 28 + ((lng - 73) / 62) * 584,
    y: 18 + ((54 - lat) / 36) * 424,
  }
}
const basePoints = computed(() =>
  placeGroups.value.map((g) => ({ ...g, ...project(g.latitude, g.longitude) })),
)

// ---- 视图变换：支持滚轮缩放 + 拖拽平移 ----
const BASE = { x: 0, y: 0, w: 640, h: 460 }
const view = ref({ ...BASE })
const scale = computed(() => BASE.w / view.value.w)
const zoomPct = computed(() => Math.round(scale.value * 100))
const activePlace = ref(null)
const hoverPlace = ref(null)

function clampView(v) {
  // 最多放大 32 倍（viewBox 宽最小 20），缩小回全图
  const w = Math.min(BASE.w, Math.max(20, v.w))
  const h = w * (BASE.h / BASE.w)
  return {
    w,
    h,
    x: Math.min(BASE.w - w, Math.max(0, v.x)),
    y: Math.min(BASE.h - h, Math.max(0, v.y)),
  }
}

// ---- 防重叠布局：屏幕上挨得太近的点螺旋散开，用引线连回真实坐标 ----
// 半径按"屏幕像素"恒定：缩放越大，SVG 单位半径越小，点之间自然分开。
const layoutPoints = computed(() => {
  const s = scale.value                       // 1 = 全图, 越大越放大
  const unit = 1 / s                           // 1 屏幕px 对应的 SVG 单位
  const baseRadius = 3.2 * unit                // 精致小圆点（屏幕恒定 3.2px）
  const minDist = baseRadius * 3.2             // 触发散开的最小间距
  const placed = []

  //  poetry 多的点优先占住原位，其余点绕开
  const ordered = [...basePoints.value].sort((a, b) => b.poems.length - a.poems.length)
  for (const p of ordered) {
    let dx = 0
    let dy = 0
    let ring = 0
    // 最多尝试若干圈，找不与已放点冲突的位置
    for (ring = 0; ring < 12; ring++) {
      const count = ring === 0 ? 1 : ring * 8
      let found = false
      for (let i = 0; i < count; i++) {
        const angle = (i / count) * Math.PI * 2 + ring * 0.4
        const dist = ring === 0 ? 0 : ring * minDist
        const tx = p.x + Math.cos(angle) * dist
        const ty = p.y + Math.sin(angle) * dist
        const collide = placed.some((q) => Math.hypot(q.mx - tx, q.my - ty) < minDist)
        if (!collide) {
          dx = tx - p.x
          dy = ty - p.y
          found = true
          break
        }
      }
      if (found) break
    }
    placed.push({
      ...p,
      mx: p.x + dx,
      my: p.y + dy,
      radius: baseRadius,
      coreRadius: baseRadius * 0.34,
      hasLeader: Math.hypot(dx, dy) > baseRadius * 0.8,
      strokeWidth: Math.max(0.5, 1.2 * unit),
    })
  }
  return placed
})

function zoomAt(clientX, clientY, factor, svgEl) {
  if (!svgEl) return
  const rect = svgEl.getBoundingClientRect()
  const rx = (clientX - rect.left) / rect.width
  const ry = (clientY - rect.top) / rect.height
  const cur = view.value
  const nx = cur.x + rx * cur.w * (1 - 1 / factor)
  const ny = cur.y + ry * cur.h * (1 - 1 / factor)
  view.value = clampView({ ...cur, x: nx, y: ny, w: cur.w / factor })
}

function onWheel(event) {
  event.preventDefault()
  const factor = event.deltaY < 0 ? 1.18 : 1 / 1.18
  zoomAt(event.clientX, event.clientY, factor, event.currentTarget)
}

function zoomButton(factor) {
  const svg = document.querySelector('.poem-map')
  const rect = svg?.getBoundingClientRect()
  if (!rect) return
  zoomAt(rect.left + rect.width / 2, rect.top + rect.height / 2, factor, svg)
}

function resetView() {
  view.value = { ...BASE }
}

// 拖拽平移：超过阈值才算拖拽，避免吞掉圆点的 click
let dragging = false
let dragStart = null
const DRAG_THRESHOLD = 4 // px
function onPointerDown(event) {
  if (event.button !== 0) return
  dragStart = { x: event.clientX, y: event.clientY, view: { ...view.value } }
  dragging = false
}
function onPointerMove(event) {
  if (!dragStart) return
  const moved = Math.hypot(event.clientX - dragStart.x, event.clientY - dragStart.y)
  if (!dragging && moved < DRAG_THRESHOLD) return
  if (!dragging) {
    dragging = true
    event.currentTarget.setPointerCapture?.(event.pointerId)
  }
  const rect = event.currentTarget.getBoundingClientRect()
  const dx = ((event.clientX - dragStart.x) / rect.width) * dragStart.view.w
  const dy = ((event.clientY - dragStart.y) / rect.height) * dragStart.view.h
  view.value = clampView({
    ...dragStart.view,
    x: dragStart.view.x - dx,
    y: dragStart.view.y - dy,
  })
}
function onPointerUp() {
  dragging = false
  dragStart = null
}

function selectPlace(group) {
  activePlace.value = group
}

function openPoem(poem) {
  router.push({ name: 'poem', params: { id: poem.id } })
}

// 标记半径随聚类数量变化
function radiusFor(count) {
  return Math.min(16, 6 + Math.log2(count + 1) * 2.2)
}
</script>

<template>
  <main class="map-page">
    <header class="page-heading">
      <p class="eyebrow">游戏 · 山河寻踪</p>
      <h1>诗词地图</h1>
      <p>仿古舆图 · 500 首诗词散落山河。滚轮缩放、拖动平移，点亮一处看遍在此写下的诗。</p>
    </header>

    <section class="map-toolbar">
      <label for="dynasty-select">朝代</label>
      <select id="dynasty-select" v-model="selectedDynasty">
        <option v-for="d in dynasties" :key="d" :value="d">{{ d }}</option>
      </select>
      <label for="theme-select">主题</label>
      <select id="theme-select" v-model="selectedTheme">
        <option v-for="t in themes" :key="t" :value="t">{{ t }}</option>
      </select>
      <input v-model="searchQuery" class="map-search" type="search" placeholder="搜诗词 / 诗人 / 地名" aria-label="搜索诗词地点">
      <span class="map-count">{{ filteredPoems.length }} 首 · {{ placeGroups.length }} 处</span>
    </section>

    <figure class="map-figure">
      <svg
        class="poem-map"
        :viewBox="`${view.x} ${view.y} ${view.w} ${view.h}`"
        role="group"
        aria-label="可缩放拖拽的诗词地点地图"
        @wheel="onWheel"
        @pointerdown="onPointerDown"
        @pointermove="onPointerMove"
        @pointerup="onPointerUp"
        @pointercancel="onPointerUp"
      >
        <defs>
          <!-- 宣纸纹理：程序化，无外部图片 -->
          <filter id="paper-grain" x="0" y="0" width="100%" height="100%">
            <feTurbulence type="fractalNoise" baseFrequency="0.7" numOctaves="3" stitchTiles="stitch" result="noise" />
            <feColorMatrix in="noise" type="saturate" values="0" result="gray" />
            <feComponentTransfer in="gray" result="faded">
              <feFuncA type="linear" slope="0.06" />
            </feComponentTransfer>
            <feBlend in="SourceGraphic" in2="faded" mode="multiply" />
          </filter>
          <pattern id="map-grid" width="40" height="40" patternUnits="userSpaceOnUse">
            <path d="M 40 0 L 0 0 0 40" fill="none" stroke="#6f7a68" stroke-opacity=".13" stroke-width=".6" />
          </pattern>
          <!-- 国土轮廓作为色块裁剪区，保证朝代淡色只在境内渲染 -->
          <clipPath id="china-clip">
            <path d="M32.7 188.8 L45.0 177.0 L61.0 171.1 L75.1 165.2 L93.9 153.4 L117.5 124.0 L141.0 100.4 L159.9 76.9 L188.1 82.8 L207.0 100.4 L235.2 135.8 L249.4 149.9 L272.9 153.4 L296.5 153.4 L329.4 161.7 L357.7 153.4 L381.2 153.4 L395.4 141.7 L418.9 106.3 L437.7 88.7 L461.3 65.1 L470.7 41.6 L494.3 23.9 L513.1 26.2 L531.9 41.6 L550.8 65.1 L569.6 82.8 L588.5 88.7 L607.3 84.0 L612.0 86.3 L597.9 112.2 L579.0 124.0 L569.6 149.9 L555.5 159.3 L546.1 165.2 L531.9 173.5 L513.1 182.9 L499.0 185.2 L484.8 194.7 L480.1 200.6 L466.0 194.7 L451.9 204.1 L447.2 212.3 L461.3 208.8 L480.1 212.3 L494.3 213.5 L484.8 224.1 L475.4 230.0 L466.0 241.8 L475.4 253.6 L484.8 271.2 L487.7 288.9 L484.8 294.8 L475.4 300.7 L470.7 318.3 L475.4 330.1 L466.0 341.9 L456.6 353.7 L447.2 365.4 L433.0 377.2 L418.9 385.5 L409.5 392.5 L390.6 400.8 L381.2 406.7 L371.8 400.8 L362.4 397.2 L348.3 400.8 L338.8 394.9 L324.7 389.0 L310.6 385.5 L296.5 389.0 L282.3 400.8 L272.9 389.0 L263.5 371.3 L258.8 353.7 L258.8 330.1 L244.6 318.3 L225.8 312.4 L207.0 324.2 L188.1 324.2 L169.3 330.1 L141.0 318.3 L112.8 300.7 L89.2 277.1 L75.1 253.6 L61.0 235.9 L46.8 224.1 L37.4 212.3 Z" />
          </clipPath>
        </defs>

        <!-- 宣纸底 -->
        <rect x="-32" y="-23" width="704" height="506" :fill="palette.land" filter="url(#paper-grain)" />
        <rect x="-32" y="-23" width="704" height="506" fill="url(#map-grid)" />
        <!-- 朝代淡色文化圈（装饰性，不表示精确疆域） -->
        <g clip-path="url(#china-clip)" :opacity="selectedDynasty === '全部' ? 0.35 : 0.6">
          <ellipse cx="360" cy="285" rx="145" ry="115" :fill="palette.deep" opacity=".55" />
          <ellipse cx="440" cy="320" rx="105" ry="95" :fill="palette.deep" opacity=".4" />
          <ellipse cx="270" cy="225" rx="95" ry="80" :fill="palette.deep" opacity=".35" />
        </g>
        <path
          class="china-outline"
          d="M32.7 188.8 L45.0 177.0 L61.0 171.1 L75.1 165.2 L93.9 153.4 L117.5 124.0 L141.0 100.4 L159.9 76.9 L188.1 82.8 L207.0 100.4 L235.2 135.8 L249.4 149.9 L272.9 153.4 L296.5 153.4 L329.4 161.7 L357.7 153.4 L381.2 153.4 L395.4 141.7 L418.9 106.3 L437.7 88.7 L461.3 65.1 L470.7 41.6 L494.3 23.9 L513.1 26.2 L531.9 41.6 L550.8 65.1 L569.6 82.8 L588.5 88.7 L607.3 84.0 L612.0 86.3 L597.9 112.2 L579.0 124.0 L569.6 149.9 L555.5 159.3 L546.1 165.2 L531.9 173.5 L513.1 182.9 L499.0 185.2 L484.8 194.7 L480.1 200.6 L466.0 194.7 L451.9 204.1 L447.2 212.3 L461.3 208.8 L480.1 212.3 L494.3 213.5 L484.8 224.1 L475.4 230.0 L466.0 241.8 L475.4 253.6 L484.8 271.2 L487.7 288.9 L484.8 294.8 L475.4 300.7 L470.7 318.3 L475.4 330.1 L466.0 341.9 L456.6 353.7 L447.2 365.4 L433.0 377.2 L418.9 385.5 L409.5 392.5 L390.6 400.8 L381.2 406.7 L371.8 400.8 L362.4 397.2 L348.3 400.8 L338.8 394.9 L324.7 389.0 L310.6 385.5 L296.5 389.0 L282.3 400.8 L272.9 389.0 L263.5 371.3 L258.8 353.7 L258.8 330.1 L244.6 318.3 L225.8 312.4 L207.0 324.2 L188.1 324.2 L169.3 330.1 L141.0 318.3 L112.8 300.7 L89.2 277.1 L75.1 253.6 L61.0 235.9 L46.8 224.1 L37.4 212.3 Z"
          :stroke="palette.accent"
        />
        <path class="china-island" d="M488.6 356.0 L485.8 357.2 L483.9 359.6 L480.1 363.1 L477.3 367.8 L473.5 372.5 L472.6 377.2 L471.7 381.9 L473.5 386.6 L475.4 391.4 L478.2 394.9 L481.1 396.1 L483.9 394.9 L485.8 391.4 L486.7 386.6 L487.7 381.9 L488.6 377.2 L488.6 371.3 L487.7 366.6 L488.6 361.9Z" :stroke="palette.accent" />
        <path class="china-island" d="M382.2 417.3 L385.9 417.3 L385.0 419.6 L382.2 423.2 L379.3 425.5 L376.5 426.7 L373.7 425.5 L371.8 423.2 L369.9 419.6 L369.0 416.1 L370.9 413.7 L373.7 412.6 L376.5 413.7 L379.3 414.9Z" :stroke="palette.accent" />
        <path class="map-river" d="M197.5 259.4 L244.6 271.2 L277.6 283.0 L315.3 294.8 L325.7 314.8 L343.5 305.4 L362.4 291.2 L376.5 291.2 L395.4 296.0 L417.0 293.6 L433.0 304.2 L451.9 290.1 L466.0 284.2 L480.1 284.2" />
        <path class="map-river" d="M244.6 241.8 L291.7 235.9 L318.1 228.8 L338.8 212.3 L348.3 194.7 L376.5 177.0 L385.9 173.5 L381.2 194.7 L376.5 212.3 L390.6 224.1 L409.5 241.8 L423.6 235.9 L442.5 224.1 L456.6 212.3" />
        <text class="map-label river-label" x="408" y="286">长江</text>
        <text class="map-label river-label" x="356" y="209">黄河</text>

        <!-- 仿古地图装饰：外框、图名、图例、比例尺、罗盘 -->
        <g class="map-ornament" :stroke="palette.accent">
          <rect x="6" y="6" width="628" height="448" fill="none" stroke-width="1.4" opacity=".5" />
          <rect x="11" y="11" width="618" height="438" fill="none" stroke-width=".5" opacity=".35" />
        </g>
        <g class="map-legend">
          <rect x="24" y="376" width="150" height="66" rx="3" fill="#fffdf5" fill-opacity=".82" :stroke="palette.accent" stroke-opacity=".45" stroke-width=".8" />
          <text x="34" y="393" class="legend-title">诗韵舆图 · 图例</text>
          <circle cx="40" cy="407" r="5" fill="#fffdf5" :stroke="palette.accent" stroke-width="1.6" />
          <text x="52" y="411" class="legend-text">诗词地点（悬停看首数）</text>
          <line x1="34" y1="424" x2="66" y2="424" :stroke="palette.accent" stroke-width="1" stroke-dasharray="2 2" />
          <text x="72" y="427" class="legend-text">虚线指向真实位置</text>
        </g>
        <g class="map-compass" :transform="'translate(600,60)'" :stroke="palette.accent">
          <circle r="17" fill="#fffdf5" fill-opacity=".6" stroke-width=".8" />
          <path d="M0 -13 L3 -3 0 0 -3 -3Z" fill="currentColor" stroke="none" />
          <path d="M0 13 L3 3 0 0 -3 3Z" fill="none" stroke-width=".8" />
          <text x="0" y="-21" class="compass-n" text-anchor="middle">北</text>
        </g>
        <g class="map-scale" :transform="'translate(470,430)'" :stroke="palette.accent">
          <line x1="0" y1="0" x2="90" y2="0" stroke-width="1.2" />
          <line x1="0" y1="-4" x2="0" y2="4" stroke-width="1.2" />
          <line x1="45" y1="-3" x2="45" y2="3" stroke-width=".8" />
          <line x1="90" y1="-4" x2="90" y2="4" stroke-width="1.2" />
          <text x="45" y="14" class="scale-text" text-anchor="middle">约 500 公里（示意）</text>
        </g>

        <g
          v-for="group in layoutPoints"
          :key="group.key"
          class="poem-map-point"
          :class="{ active: activePlace?.key === group.key }"
          role="button"
          tabindex="0"
          :aria-label="`${group.ancientName}：${group.poems.length} 首诗，点击查看`"
          @click.stop="selectPlace(group)"
          @pointerenter="hoverPlace = group"
          @pointerleave="hoverPlace = null"
          @focus="hoverPlace = group"
          @blur="hoverPlace = null"
          @keydown.enter.prevent="selectPlace(group)"
          @keydown.space.prevent="selectPlace(group)"
        >
          <title>{{ group.ancientName }} · {{ group.poems.length }} 首诗</title>
          <line
            v-if="group.hasLeader"
            class="point-leader"
            :x1="group.x" :y1="group.y"
            :x2="group.mx" :y2="group.my"
            :stroke-width="Math.max(0.4, 0.7 * (1 / scale))"
          />
          <!-- 精美小圆点：柔光晕 + 实心点，无数字 -->
          <circle class="point-glow" :cx="group.mx" :cy="group.my" :r="group.radius * 2.2" />
          <circle class="point-dot" :cx="group.mx" :cy="group.my" :r="group.radius" />
          <circle class="point-hit" :cx="group.mx" :cy="group.my" :r="Math.max(group.radius * 2.4, 9 / scale)" />
        </g>

        <!-- 悬停提示：浮在圆点上方，不遮挡标记；尺寸按缩放换算为恒定屏幕像素 -->
        <g v-if="hoverPlace" class="map-hover-tip" pointer-events="none">
          <g :transform="`translate(${hoverPlace.mx}, ${hoverPlace.my - 14 / scale}) scale(${1 / scale})`">
            <rect x="-52" y="-30" width="104" height="27" rx="6"
                  fill="#fffdf5" fill-opacity=".96" stroke="#8a9a83" stroke-width="1" />
            <path d="M -4 -3 L 0 2 L 4 -3 Z" fill="#fffdf5" stroke="#8a9a83" stroke-width="1" />
            <text x="0" y="-12" text-anchor="middle" class="tip-text">
              {{ hoverPlace.ancientName }} · {{ hoverPlace.poems.length }} 首
            </text>
          </g>
        </g>
      </svg>

      <div class="zoom-controls">
        <button type="button" aria-label="放大" @click="zoomButton(1.3)">＋</button>
        <span>{{ zoomPct }}%</span>
        <button type="button" aria-label="缩小" @click="zoomButton(1 / 1.3)">－</button>
        <button type="button" aria-label="重置视图" @click="resetView">⟲</button>
      </div>
      <figcaption class="map-caption">滚轮缩放 · 按住拖动 · 点击圆点查看此地诗词</figcaption>
    </figure>

    <!-- 选中地点的诗词列表 -->
    <section v-if="activePlace" class="place-panel" aria-label="地点诗词">
      <header class="place-panel-head">
        <div>
          <p class="eyebrow">{{ activePlace.modernName }}</p>
          <h2>{{ activePlace.ancientName }} · {{ activePlace.poems.length }} 首</h2>
        </div>
        <button type="button" class="place-close" @click="activePlace = null">收起 ✕</button>
      </header>
      <div class="poem-grid">
        <button
          v-for="poem in activePlace.poems"
          :key="poem.id"
          type="button"
          class="poem-chip"
          @click="openPoem(poem)"
        >
          <span class="chip-title">《{{ poem.title }}》</span>
          <span class="chip-meta">{{ poem.dynasty }} · {{ poem.author }}</span>
        </button>
      </div>
    </section>

    <p class="map-attribution-note">
      本图为本地绘制的仿古地理示意（含台湾及南海诸岛轮廓），仅用于文化展示、不作导航；朝代淡色块为装饰性文化圈，不表示精确疆域。地点按诗词文本线索、作者活动地或朝代文化中心推断，坐标为地名附近的约略位置。
    </p>
  </main>
</template>

<style scoped>
.map-page { width: min(100%, 980px); margin: 0 auto; }
.page-heading { margin-bottom: 1.4rem; text-align: center; }
.eyebrow { margin: 0 0 0.5rem; color: var(--accent, #65846c); font-size: 0.75rem; letter-spacing: 0.12em; }
.page-heading h1 { margin: 0 0 0.55rem; font-family: var(--poem-font, "Songti SC", serif); font-size: clamp(2rem, 5vw, 2.6rem); }
.page-heading > p:last-child, .map-attribution-note, .map-caption { color: var(--text-secondary, #718071); font-size: 0.82rem; line-height: 1.7; }

.map-toolbar { display: flex; align-items: center; flex-wrap: wrap; gap: 0.6rem; margin-bottom: 0.8rem; color: var(--text-secondary, #718071); font-size: 0.85rem; }
.map-toolbar select, .map-search { padding: 0.55rem 0.7rem; border: 1px solid var(--border, rgba(47,63,49,.18)); border-radius: 0.65rem; color: var(--text, #28382e); background: var(--card-surface, #fffefa); font: inherit; font-size: 0.85rem; }
.map-search { flex: 1; min-width: 12rem; }
.map-count { margin-left: auto; font-weight: 600; }

.map-figure { position: relative; margin: 0; overflow: hidden; border: 1px solid rgba(90,110,85,.32); border-radius: 4px; background: #e9ecdf; box-shadow: inset 0 0 40px rgba(90,80,50,.08), 0 6px 22px rgba(40,56,46,.09); }
.poem-map { display: block; width: 100%; height: clamp(360px, 56vh, 580px); background: #e9ecdf; cursor: grab; touch-action: none; user-select: none; }
.poem-map:active { cursor: grabbing; }
.china-outline { fill: transparent; stroke-width: 1.8; stroke-linejoin: round; }
.china-island { fill: transparent; stroke-width: 1.1; }
.map-river { fill: none; stroke: #8aa9ad; stroke-width: 1.6; stroke-linecap: round; stroke-linejoin: round; opacity: .75; pointer-events: none; }
.map-label { fill: #5c6b5b; font-family: var(--poem-font, "Songti SC", serif); text-anchor: middle; pointer-events: none; }
.river-label { fill: #5b7f86; font-size: 10px; }
.map-ornament { fill: none; pointer-events: none; }
.legend-title { fill: #4a5c49; font-family: var(--poem-font, "Songti SC", serif); font-size: 11px; font-weight: 700; }
.legend-text { fill: #5c6b5b; font-size: 9px; }
.map-compass, .map-scale { fill: #4a5c49; pointer-events: none; }
.map-compass { color: #5a7a63; }
.compass-n { fill: #4a5c49; font-family: var(--poem-font, "Songti SC", serif); font-size: 10px; }
.scale-text { fill: #5c6b5b; font-size: 8px; }

.poem-map-point { cursor: pointer; outline: none; }
.point-leader { stroke: #7d9179; stroke-opacity: .5; stroke-dasharray: 2 2; pointer-events: none; }
.point-glow { fill: #7d9a78; fill-opacity: .18; pointer-events: none; transition: fill-opacity 150ms ease; }
.point-dot { fill: #5f7d60; stroke: #fffdf5; stroke-width: .7; pointer-events: none; transition: fill 150ms ease, r 150ms ease; }
.point-hit { fill: transparent; }
.poem-map-point:hover .point-glow, .poem-map-point:focus .point-glow, .poem-map-point.active .point-glow { fill-opacity: .38; fill: #b9834a; }
.poem-map-point:hover .point-dot, .poem-map-point:focus .point-dot, .poem-map-point.active .point-dot { fill: #b9834a; }
.map-hover-tip .tip-text { fill: #4a5c49; font-family: var(--poem-font, "Songti SC", serif); font-size: 11px; font-weight: 700; }

.zoom-controls { position: absolute; top: 0.8rem; right: 0.8rem; display: flex; align-items: center; gap: 0.3rem; padding: 0.3rem; border: 1px solid var(--border, rgba(47,63,49,.14)); border-radius: 999px; background: rgba(255,254,250,.92); }
.zoom-controls button { width: 1.9rem; height: 1.9rem; border: none; border-radius: 50%; color: var(--accent, #65846c); background: transparent; cursor: pointer; font-size: 1rem; }
.zoom-controls button:hover { background: color-mix(in srgb, var(--accent, #65846c) 14%, transparent); }
.zoom-controls span { min-width: 2.6rem; text-align: center; font-size: 0.75rem; color: var(--text-secondary, #718071); }
.map-caption { margin: 0; padding: 0.65rem 0.9rem; border-top: 1px solid var(--border, rgba(47,63,49,.1)); text-align: center; }

.place-panel { margin-top: 1rem; padding: 1.1rem 1.2rem; border: 1px solid color-mix(in srgb, var(--accent, #65846c) 20%, transparent); border-radius: 1rem; background: var(--card-surface, #fffefa); }
.place-panel-head { display: flex; align-items: flex-start; justify-content: space-between; gap: 1rem; margin-bottom: 0.8rem; }
.place-panel-head h2 { margin: 0; font-family: var(--poem-font, "Songti SC", serif); font-size: 1.25rem; }
.place-close { padding: 0.35rem 0.7rem; border: 1px solid var(--border, rgba(47,63,49,.16)); border-radius: 999px; color: var(--text-secondary, #718071); background: transparent; cursor: pointer; font: inherit; font-size: 0.75rem; }
.poem-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 0.55rem; max-height: 320px; overflow-y: auto; }
.poem-chip { display: grid; gap: 0.2rem; padding: 0.6rem 0.75rem; border: 1px solid var(--border, rgba(47,63,49,.12)); border-radius: 0.7rem; text-align: left; background: transparent; cursor: pointer; font: inherit; }
.poem-chip:hover { border-color: var(--accent, #65846c); background: color-mix(in srgb, var(--accent, #65846c) 8%, transparent); }
.chip-title { color: var(--text, #28382e); font-family: var(--poem-font, "Songti SC", serif); font-size: 0.92rem; }
.chip-meta { color: var(--text-secondary, #718071); font-size: 0.72rem; }

.map-attribution-note { margin-top: 1rem; }
@media (max-width: 520px) { .map-count { width: 100%; margin-left: 0; } }
</style>
