<template>
  <div class="table-toolbar">
    <div class="toolbar-left">
      <button class="toolbar-btn primary" @click="addRecord">
        <Plus class="w-4 h-4" />
        添加记录
      </button>
      <button class="toolbar-btn" @click="toggleFieldManager">
        <Settings class="w-4 h-4" />
        字段配置
      </button>
      <button class="toolbar-btn" @click="toggleSortModal">
        <ArrowUpDown class="w-4 h-4" />
        表单配置
      </button>
      <button class="toolbar-btn" @click="toggleFilterModal">
        <ArrowUpDown class="w-4 h-4" />
        筛选
      </button>
      <button class="toolbar-btn" @click="add100">
        <ArrowUpDown class="w-4 h-4" />
        添加100
      </button>
      <!-- <button class="toolbar-btn" @click="add1000">
        <ArrowUpDown class="w-4 h-4" />
        添加1000
      </button> -->
      <button class="toolbar-btn" @click="add10000">
        <ArrowUpDown class="w-4 h-4" />
        添加10000
      </button>
      <!-- <button class="toolbar-btn" @click="addGroup">
        分组
      </button> -->
      <!-- <button class="toolbar-btn" @click="showRenderCount">
        渲染了多少条
      </button> -->
      <button class="toolbar-btn" @click="clearLocalStorage">
        清空localstorage
      </button>
    </div>
    <div class="toolbar-right">
      <button class="toolbar-btn" @click="exportData">
        <Download class="w-4 h-4" />
        导出
      </button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, inject, nextTick, ref } from 'vue'
import {
  Plus,
  Settings,
  Eye,
  Filter,
  Layers,
  ArrowUpDown,
  FileText,
  Download
} from 'lucide-vue-next'
import { useRouter } from "vue-router"
import { useTableStore } from '@/stores/table'

const tableStore = useTableStore()

const router = useRouter()

// 从父组件注入的模态框状态
const showFieldManager = inject('showFieldManager')
const showFilterModal = inject('showFilterModal')
const showGroupModal = inject('showGroupModal')
const showFormGenerator = inject('showFormGenerator')

const showViewConfig = ref(false)
const showSortModal = ref(false)

const activeFiltersCount = computed(() => tableStore.filters.length)
const activeSortsCount = computed(() => tableStore.sorts.length)
const groupBy = computed(() => tableStore.groupBy)

const emits = defineEmits(['show-render-count'])


const addGroup = () => {
  tableStore.updateGroupBy("priority")
}

// 通过这里就可以看出，目前 TableView 里渲染时是把所有的数据都渲染了，没有使用虚拟渲染
const showRenderCount = () => {
  const nodes = document.querySelectorAll('.visible-rows > .table-row')
  console.log(nodes.length, "nodes.length")
}

const addRecord = () => {
  tableStore.addRecord()
}

const add100 = async () => {
  for(let i=0;i<100;i++) {

    await nextTick()
    tableStore.addRecord()
  }
}

const add1000 = async () => {
  for(let i=0;i<1000;i++) {
    await nextTick()
    tableStore.addRecord()
  }
}

const add10000 = async () => {
  console.log('开始添加10000条记录，测试虚拟滚动性能...')
  const startTime = performance.now()
  
  for(let i=0;i<10000;i++) {
    tableStore.addRecord({
      title: `测试任务 ${i + 1}`,
      details: `这是第 ${i + 1} 条测试记录，用于验证虚拟滚动性能`,
      assignee: `用户${i % 10 + 1}`,
      status: ['进行中', '已完成', '待开始'][i % 3],
      priority: ['重要紧急', '紧急不重要', '重要不紧急'][i % 3]
    })
    
    // 每100条记录暂停一次，避免阻塞UI
    if (i % 100 === 0) {
      await nextTick()
    }
  }
  
  const endTime = performance.now()
  console.log(`添加完成，耗时: ${(endTime - startTime).toFixed(2)}ms`)
}

const clearLocalStorage = () => {
  localStorage.clear()
}

const generateForm = () => {
  if (showFormGenerator) {
    showFormGenerator.value = true
  }
}

const exportData = () => {
  tableStore.exportData()
}

const toggleFieldManager = () => {
  if (showFieldManager) {
    showFieldManager.value = !showFieldManager.value
  }
}

const toggleViewConfig = () => {
  showViewConfig.value = !showViewConfig.value
}

const toggleFilterModal = () => {
  if (showFilterModal) {
    showFilterModal.value = !showFilterModal.value
  }
}

const toggleGroupModal = () => {
  if (showGroupModal) {
    showGroupModal.value = !showGroupModal.value
  }
}

const toggleSortModal = () => {
  router.push('/form')
}
</script>

<style scoped>
.table-toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px 20px;
  background: white;
  border-bottom: 1px solid #e2e8f0;
}

.toolbar-left,
.toolbar-right {
  display: flex;
  align-items: center;
  gap: 8px;
}

.toolbar-btn {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 8px 12px;
  border: 1px solid #e2e8f0;
  background: white;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
  color: #475569;
  position: relative;
  transition: all 0.2s;
}

.toolbar-btn:hover {
  background: #f8fafc;
}

.toolbar-btn.primary {
  background: #3b82f6;
  color: white;
  border-color: #3b82f6;
}

.toolbar-btn.primary:hover {
  background: #2563eb;
}

.filter-badge,
.sort-badge {
  position: absolute;
  top: -6px;
  right: -6px;
  background: #ef4444;
  color: white;
  font-size: 10px;
  font-weight: 600;
  padding: 2px 6px;
  border-radius: 10px;
  min-width: 16px;
  height: 16px;
  display: flex;
  align-items: center;
  justify-content: center;
}

@media (max-width: 768px) {
  .table-toolbar {
    flex-direction: column;
    gap: 12px;
    align-items: stretch;
  }

  .toolbar-left,
  .toolbar-right {
    justify-content: center;
    flex-wrap: wrap;
  }

  .toolbar-btn {
    font-size: 12px;
    padding: 6px 8px;
  }
}
</style>
