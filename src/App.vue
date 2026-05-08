<script setup lang="ts">
import { ref, computed } from 'vue'
import { 
  FileText, 
  BookOpen, 
  Users, 
  ClipboardCheck, 
  Calendar, 
  BarChart3, 
  School,
  FileBadge,
  UserPlus,
  Target,
  ArrowRight,
  TrendingUp,
  CreditCard
} from 'lucide-vue-next'

type Category = 'personal' | 'teaching' | 'classroom'

const activeCategory = ref<Category>('personal')
const sidebarOpen = ref(true)
const activeTeachingItem = ref<string | null>(null)

function handleOpen(item: string) {
  activeTeachingItem.value = item
}

function backToTeaching() {
  activeTeachingItem.value = null
}

const categories = [
  { id: 'personal', name: '个人档案', icon: FileText, color: 'bg-amber-100 text-amber-700' },
  { id: 'teaching', name: '教学管理', icon: BookOpen, color: 'bg-emerald-100 text-emerald-700' },
  { id: 'classroom', name: '教室管理', icon: School, color: 'bg-sky-100 text-sky-700' },
]

// Mock data based on mind map
const personalData = [
  { title: '入职表单', icon: ClipboardCheck, desc: '基础信息采集与核对', status: '已完成' },
  { title: '入职培训', icon: FileBadge, desc: '培训日期: 2024-03-10, 内容: 教学规范', status: '待办' },
  { title: '入职合同', icon: FileText, desc: '正式聘用合同签署', status: '已签署' },
]

const teachingSections = [
  {
    title: '教案管理',
    icon: BookOpen,
    items: ['备课', '教具准备', '素材整理']
  },
  {
    title: '教学计划',
    icon: Calendar,
    items: ['1月', '2月', '3月', '教学总结（每周家长群总结及作业）', '教学计划变动']
  },
  {
    title: '学生情况',
    icon: Users,
    items: ['学生个体化分析', '针对XXX学生的专项指导']
  },
  {
    title: '成果评估',
    icon: TrendingUp,
    items: ['班级人数变化', 'HSK考级通过率', '老师打分表格']
  }
]

const classroomData = [
  { title: '学生出勤表', icon: ClipboardCheck, stats: '今日出勤: 18/20' },
  { title: '学生缴费表', icon: CreditCard, stats: '已缴费: 15, 逾期: 2' }
]

</script>

<template>
  <div class="flex h-screen bg-slate-50 font-sans text-slate-900">
    <!-- Sidebar -->
    <aside 
      class="bg-white border-r border-slate-200 transition-all duration-300 flex flex-col"
      :class="sidebarOpen ? 'w-56' : 'w-16'"
    >
      <div class="p-4 flex items-center gap-2 border-b border-slate-100">
        <div class="w-7 h-7 bg-slate-900 rounded flex items-center justify-center text-white font-bold text-sm">1</div>
        <span v-if="sidebarOpen" class="font-bold tracking-tight text-sm">1号教室</span>
      </div>

      <nav class="flex-1 mt-2 px-2 space-y-0.5">
        <button 
          v-for="cat in categories" 
          :key="cat.id"
          @click="activeCategory = cat.id as Category"
          class="w-full flex items-center gap-2 px-3 py-2 rounded-md transition-all duration-200 text-xs font-medium"
          :class="activeCategory === cat.id ? 'bg-slate-100 text-slate-900' : 'text-slate-500 hover:bg-slate-50 hover:text-slate-900'"
        >
          <component :is="cat.icon" class="w-4 h-4" />
          <span v-if="sidebarOpen">{{ cat.name }}</span>
        </button>
      </nav>

      <div class="p-3 border-t border-slate-100">
        <button 
          @click="sidebarOpen = !sidebarOpen"
          class="p-1.5 hover:bg-slate-100 rounded-md text-slate-400 w-full flex justify-center"
        >
          <ArrowRight :class="sidebarOpen ? 'rotate-180' : ''" class="w-4 h-4 transition-transform" />
        </button>
      </div>
    </aside>

    <!-- Main Content -->
    <main class="flex-1 overflow-y-auto p-6 lg:p-8">
      <!-- Header -->
      <header class="mb-6 flex justify-between items-center bg-white p-4 rounded-lg border border-slate-200 shadow-sm">
        <div>
          <h2 class="text-[10px] font-bold uppercase tracking-widest text-slate-400 mb-0.5">
            {{ activeCategory.toUpperCase() }}
          </h2>
          <h1 class="text-xl font-semibold tracking-tight text-slate-900 capitalize">
            {{ categories.find(c => c.id === activeCategory)?.name }}
          </h1>
        </div>
        <div class="flex items-center gap-2">
          <div class="text-right hidden sm:block">
            <div class="font-semibold text-xs">班主任</div>
            <div class="text-[10px] text-slate-400">Classroom Admin</div>
          </div>
          <div class="w-8 h-8 rounded-full bg-slate-200"></div>
        </div>
      </header>

      <!-- Content Views -->
      <div v-if="activeCategory === 'personal'" class="grid grid-cols-1 md:grid-cols-3 gap-4">
        <div 
          v-for="(card, i) in personalData" 
          :key="i"
          class="bg-white p-5 rounded-lg border border-slate-200 shadow-sm hover:shadow-md transition-shadow cursor-pointer group"
        >
          <div class="w-10 h-10 rounded-md bg-slate-50 text-slate-600 flex items-center justify-center mb-4 group-hover:bg-slate-100">
            <component :is="card.icon" class="w-5 h-5" />
          </div>
          <h3 class="text-sm font-semibold mb-1">{{ card.title }}</h3>
          <p class="text-slate-500 text-xs mb-4 leading-relaxed">{{ card.desc }}</p>
          <div class="flex items-center justify-between">
            <span 
              class="px-2 py-0.5 rounded text-[10px] font-medium"
              :class="card.status === '已完成' || card.status === '已签署' ? 'bg-emerald-50 text-emerald-600' : 'bg-amber-50 text-amber-600'"
            >
              {{ card.status }}
            </span>
          </div>
        </div>
      </div>

      <div v-else-if="activeCategory === 'teaching'" class="space-y-6">
        <div v-if="!activeTeachingItem" class="grid grid-cols-1 lg:grid-cols-2 gap-4">
          <section v-for="(section, i) in teachingSections" :key="i" class="bg-white rounded-lg border border-slate-200 p-5 shadow-sm">
            <div class="flex items-center gap-2 mb-4">
              <div class="p-1.5 bg-slate-100 text-slate-600 rounded">
                <component :is="section.icon" class="w-4 h-4" />
              </div>
              <h3 class="text-sm font-bold">{{ section.title }}</h3>
            </div>
            <div class="space-y-1.5">
              <div 
                v-for="(item, j) in section.items" 
                :key="j"
                class="flex items-center justify-between p-2.5 bg-slate-50 rounded-md hover:bg-slate-100 group cursor-pointer transition-colors"
                @click="handleOpen(item)"
              >
                <span class="text-xs text-slate-600 group-hover:text-slate-900 transition-colors">{{ item }}</span>
                <ArrowRight class="w-3 h-3 text-slate-300 group-hover:text-slate-500 transition-colors" />
              </div>
            </div>
          </section>
        </div>
        <div v-else class="bg-white rounded-lg border border-slate-200 p-8 shadow-sm">
          <button @click="backToTeaching" class="text-xs text-slate-500 hover:text-slate-900 mb-6 flex items-center gap-1">
            <ArrowRight class="w-3 h-3 rotate-180" /> 返回列表
          </button>
          <h2 class="text-2xl font-bold mb-4">{{ activeTeachingItem }}</h2>
          <div class="p-6 bg-slate-50 rounded-md border border-dashed border-slate-200 text-slate-500 text-sm">
            <!-- Detailed Content Placeholder -->
            这是 <span class="font-semibold text-slate-800">{{ activeTeachingItem }}</span> 的详细编辑界面。在此处接入对应的功能模块。
          </div>
        </div>
      </div>

      <div v-else-if="activeCategory === 'classroom'" class="grid grid-cols-1 md:grid-cols-2 gap-6">
        <div 
          v-for="(item, i) in classroomData" 
          :key="i"
          class="bg-white overflow-hidden rounded-lg border border-slate-200 shadow-sm flex flex-col h-[300px]"
        >
          <div class="p-4 border-b border-slate-100 flex justify-between items-center">
            <div class="flex items-center gap-3">
              <div class="w-8 h-8 rounded-md bg-slate-50 text-slate-600 flex items-center justify-center">
                <component :is="item.icon" class="w-4 h-4" />
              </div>
              <div>
                <h3 class="font-bold text-sm">{{ item.title }}</h3>
                <p class="text-[10px] text-slate-400 uppercase tracking-wider">{{ item.stats }}</p>
              </div>
            </div>
          </div>
          <div class="flex-1 bg-slate-50/50 p-4 flex flex-col gap-2 overflow-y-auto">
             <!-- Mock List Content -->
             <div v-for="n in 5" :key="n" class="bg-white p-3 rounded-md flex items-center justify-between border border-slate-200 shadow-sm cursor-pointer hover:border-slate-300" @click="handleOpen(`record ${n}`)">
                <div class="flex items-center gap-2">
                  <div class="w-6 h-6 rounded-full bg-slate-100 flex items-center justify-center text-[10px] font-bold">{{n}}</div>
                  <span class="text-xs font-medium text-slate-700">学生姓名 {{n}}</span>
                </div>
                <div class="h-1.5 w-10 bg-slate-100 rounded-full overflow-hidden">
                  <div class="h-full bg-slate-400" :style="{ width: Math.random() * 100 + '%' }"></div>
                </div>
             </div>
          </div>
        </div>
      </div>
    </main>
  </div>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');

body {
  font-family: 'Inter', sans-serif;
  -webkit-font-smoothing: antialiased;
}
</style>
