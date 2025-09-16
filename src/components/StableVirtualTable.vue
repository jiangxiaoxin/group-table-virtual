<template>
  <div class="stable-virtual-table" ref="containerRef">
    <!-- 表格头部 -->
    <div class="table-header">
      <div class="header-cell checkbox-cell">
        <input 
          type="checkbox" 
          :checked="allSelected"
          @change="toggleSelectAll"
        />
      </div>
      <div 
        v-for="field in visibleFields" 
        :key="field.id"
        class="header-cell"
        :style="{ width: field.width + 'px' }"
      >
        <component :is="getFieldIcon(field.type)" class="w-4 h-4" />
        <span>{{ field.name }}</span>
      </div>
    </div>

    <!-- 虚拟滚动容器 -->
    <div 
      class="table-body" 
      ref="scrollContainerRef"
      @scroll="handleScroll"
      :style="{ height: containerHeight + 'px' }"
    >
      <!-- 滚动内容容器 - 设置总高度 -->
      <div class="scroll-content" :style="{ height: totalHeight + 'px' }">
        <!-- 可见行容器 - 使用 transform 定位 -->
        <div 
          class="visible-rows"
          :style="{ 
            transform: `translateY(${renderOffset}px)`,
            height: renderHeight + 'px'
          }"
        >
          <div
            v-for="(record, index) in visibleRecords"
            :key="record.id"
            class="table-row"
            :class="{ selected: selectedRecords.includes(record.id) }"
            :style="{ 
              height: rowHeight + 'px',
              transform: `translateY(${index * rowHeight}px)`
            }"
          >
            <!-- 复选框列 -->
            <div class="row-cell checkbox-cell">
              <input 
                type="checkbox" 
                :checked="selectedRecords.includes(record.id)"
                @change="toggleRecordSelection(record.id)"
              />
            </div>
            
            <!-- 数据列 -->
            <div 
              v-for="field in visibleFields"
              :key="field.id"
              class="row-cell"
              :style="{ width: field.width + 'px' }"
              @dblclick="startEditCell(record.id, field.id)"
            >
              <!-- 编辑模式 -->
              <CellEditor
                v-if="editingCell?.recordId === record.id && editingCell?.fieldId === field.id"
                :value="record[field.id]"
                :field="field"
                @update="updateRecord(record.id, { [field.id]: $event })"
                @finish="finishEditCell"
                @cancel="finishEditCell"
              />
              
              <!-- 显示模式 -->
              <CellDisplay
                v-else
                :value="record[field.id]"
                :field="field"
              />
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- 性能监控面板 -->
    <div v-if="showDebugInfo" class="debug-panel">
      <div class="debug-item">总记录: {{ totalRecords }}</div>
      <div class="debug-item">可见: {{ visibleRecords.length }}</div>
      <div class="debug-item">范围: {{ startIndex }}-{{ endIndex }}</div>
      <div class="debug-item">滚动: {{ Math.round(scrollTop) }}px</div>
      <div class="debug-item">偏移: {{ Math.round(renderOffset) }}px</div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted, nextTick } from 'vue'
import { useTableStore } from '@/stores/table'
import { getFieldIcon } from '@/utils'
import CellDisplay from './CellDisplay.vue'
import CellEditor from './CellEditor.vue'

// Props
interface Props {
  containerHeight?: number
  rowHeight?: number
  overscan?: number
  showDebugInfo?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  containerHeight: 600,
  rowHeight: 48,
  overscan: 3, // 减少预渲染数量以提高性能
  showDebugInfo: false
})

// Store
const tableStore = useTableStore()

// Refs
const containerRef = ref<HTMLElement>()
const scrollContainerRef = ref<HTMLElement>()

// 滚动状态
const scrollTop = ref(0)
const isScrolling = ref(false)

// 安全地获取 store 数据
const visibleFields = computed(() => tableStore.visibleFields || [])
const filteredRecords = computed(() => tableStore.filteredRecords || [])
const selectedRecords = computed(() => tableStore.selectedRecords || [])
const editingCell = computed(() => tableStore.editingCell)

// 基础计算
const totalRecords = computed(() => filteredRecords.value.length)
const totalHeight = computed(() => totalRecords.value * props.rowHeight)

// 可视区域计算
const visibleCount = computed(() => Math.ceil(props.containerHeight / props.rowHeight))

// 虚拟滚动核心计算 - 使用更稳定的算法
const startIndex = computed(() => {
  if (totalRecords.value === 0) return 0
  
  const index = Math.floor(scrollTop.value / props.rowHeight)
  const withOverscan = Math.max(0, index - props.overscan)
  
  // 确保在滚动到底部时不会超出范围
  return Math.min(withOverscan, Math.max(0, totalRecords.value - visibleCount.value - props.overscan))
})

const endIndex = computed(() => {
  if (totalRecords.value === 0) return -1
  
  const end = startIndex.value + visibleCount.value + props.overscan * 2
  return Math.min(totalRecords.value - 1, end)
})

// 渲染相关计算
const visibleRecords = computed(() => {
  if (totalRecords.value === 0 || endIndex.value < 0) return []
  
  const start = startIndex.value
  const end = Math.min(endIndex.value + 1, totalRecords.value)
  
  return filteredRecords.value.slice(start, end)
})

const renderOffset = computed(() => {
  return startIndex.value * props.rowHeight
})

const renderHeight = computed(() => {
  return visibleRecords.value.length * props.rowHeight
})

// 选择状态
const allSelected = computed(() => {
  const filtered = filteredRecords.value
  const selected = selectedRecords.value
  return filtered.length > 0 && selected.length === filtered.length
})

// 滚动处理 - 使用节流和边界检查
let scrollTimer: number | null = null

const handleScroll = (event: Event) => {
  const target = event.target as HTMLElement
  const newScrollTop = target.scrollTop
  
  // 边界检查
  const maxScroll = Math.max(0, totalHeight.value - props.containerHeight)
  const clampedScrollTop = Math.max(0, Math.min(newScrollTop, maxScroll))
  
  // 防抖处理
  if (scrollTimer) {
    clearTimeout(scrollTimer)
  }
  
  isScrolling.value = true
  scrollTop.value = clampedScrollTop
  
  scrollTimer = setTimeout(() => {
    isScrolling.value = false
  }, 100)
}

// Store 方法
const {
  toggleRecordSelection,
  selectAllRecords,
  clearSelection,
  startEditCell,
  finishEditCell,
  updateRecord
} = tableStore

// 其他方法
const toggleSelectAll = () => {
  if (allSelected.value) {
    clearSelection()
  } else {
    selectAllRecords()
  }
}

// 滚动到指定位置
const scrollToIndex = (index: number) => {
  if (!scrollContainerRef.value) return
  
  const targetScrollTop = index * props.rowHeight
  scrollContainerRef.value.scrollTop = targetScrollTop
}

// 滚动到顶部
const scrollToTop = () => scrollToIndex(0)

// 滚动到底部
const scrollToBottom = () => {
  if (!scrollContainerRef.value) return
  scrollContainerRef.value.scrollTop = totalHeight.value
}

// 暴露方法给父组件
defineExpose({
  scrollToIndex,
  scrollToTop,
  scrollToBottom
})

// 生命周期
onMounted(async () => {
  await nextTick()
  
  // 确保初始状态正确
  if (scrollContainerRef.value) {
    scrollTop.value = scrollContainerRef.value.scrollTop
  }
})

onUnmounted(() => {
  if (scrollTimer) {
    clearTimeout(scrollTimer)
  }
})
</script>

<style scoped>
.stable-virtual-table {
  position: relative;
  height: 100%;
  overflow: hidden;
  background: white;
  border-radius: 8px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.table-header {
  display: flex;
  background: #f8fafc;
  border-bottom: 2px solid #e2e8f0;
  height: 48px;
  position: sticky;
  top: 0;
  z-index: 10;
}

.header-cell {
  border-right: 1px solid #e2e8f0;
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 0 12px;
  font-weight: 500;
  font-size: 14px;
  color: #374151;
  background: #f8fafc;
}

.checkbox-cell {
  width: 48px;
  min-width: 48px;
  justify-content: center;
  flex-shrink: 0;
}

.table-body {
  position: relative;
  overflow: auto;
  scrollbar-width: thin;
  scrollbar-color: #cbd5e1 #f1f5f9;
}

.table-body::-webkit-scrollbar {
  width: 8px;
  height: 8px;
}

.table-body::-webkit-scrollbar-track {
  background: #f1f5f9;
}

.table-body::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 4px;
}

.table-body::-webkit-scrollbar-thumb:hover {
  background: #94a3b8;
}

.scroll-content {
  position: relative;
  width: 100%;
}

.visible-rows {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
}

.table-row {
  position: absolute;
  left: 0;
  right: 0;
  display: flex;
  border-bottom: 1px solid #f1f5f9;
  background: white;
  transition: background-color 0.1s ease;
}

.table-row:hover {
  background: #f8fafc;
}

.table-row.selected {
  background: #eff6ff;
}

.row-cell {
  border-right: 1px solid #f1f5f9;
  display: flex;
  align-items: center;
  padding: 0 12px;
  font-size: 14px;
  color: #374151;
  overflow: hidden;
  position: relative;
}

.debug-panel {
  position: absolute;
  top: 60px;
  right: 10px;
  background: rgba(0, 0, 0, 0.8);
  color: white;
  padding: 8px;
  border-radius: 4px;
  font-size: 12px;
  font-family: monospace;
  z-index: 1000;
}

.debug-item {
  margin-bottom: 2px;
}

/* 性能优化 */
.table-row {
  contain: layout style paint;
  will-change: transform;
}

.visible-rows {
  contain: layout style paint;
  will-change: transform;
}

/* 移动端优化 */
@media (max-width: 768px) {
  .table-header {
    font-size: 12px;
  }
  
  .header-cell {
    min-width: 100px;
    padding: 0 8px;
  }
  
  .checkbox-cell {
    width: 40px;
    min-width: 40px;
  }
  
  .row-cell {
    padding: 0 8px;
    font-size: 12px;
  }
}
</style>