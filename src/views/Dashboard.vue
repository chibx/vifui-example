<script setup lang="ts">
import TaskCard, { type Task } from '@/components/TaskCard.vue'
import {
    AccordionContent,
    AccordionHeader,
    AccordionIndicator,
    AccordionItem,
    AccordionRoot,
    AccordionTrigger,
    AlertClose,
    AlertContent,
    AlertDescription,
    AlertHeader,
    AlertIcon,
    AlertRoot,
    AlertTitle,
    BreadcrumbItem,
    BreadcrumbLink,
    BreadcrumbList,
    BreadcrumbRoot,
    BreadcrumbSeparator,
    Button,
    Divider,
    Spinner,
    type AlertRootProps
} from '@vifui/core'
import { computed, onMounted, ref } from 'vue'

// State
const loading = ref(true)
const tasks = ref<Task[]>([])
const alertVisible = ref(false)
const alertMessage = ref('')
const alertType = ref<AlertRootProps['color']>('success')

// Mock Data
const categories = ['Development', 'Design', 'Marketing']
const initialTasks: Task[] = [
    { id: 1, title: 'Setup Project', description: 'Initialize Vue project with VifUI', status: 'completed', category: 'Development' },
    { id: 2, title: 'Design System', description: 'Define colors and typography', status: 'in-progress', category: 'Design' },
    { id: 3, title: 'Content Strategy', description: 'Plan content for the landing page', status: 'pending', category: 'Marketing' },
    { id: 4, title: 'Component Library', description: 'Build reusable components', status: 'pending', category: 'Development' },
]

// Computed
const activeTasks = computed(() => tasks.value.filter(t => t.status !== 'completed'))
const completedTasks = computed(() => tasks.value.filter(t => t.status === 'completed'))

// Methods
const fetchTasks = async () => {
    loading.value = true
    // Simulate API call
    setTimeout(() => {
        tasks.value = [...initialTasks]
        loading.value = false
    }, 1500)
}

const showAlert = (message: string, type: AlertRootProps['color'] = 'success') => {
    alertMessage.value = message
    alertType.value = type
    alertVisible.value = true
    // Auto hide after 3s
    setTimeout(() => {
        alertVisible.value = false
    }, 3000)
}

const handleStatusUpdate = (id: number, status: Task['status']) => {
    const task = tasks.value.find(t => t.id === id)
    if (task) {
        task.status = status
        showAlert(`Task "${task.title}" updated to ${status}`)
    }
}

const handleDelete = (id: number) => {
    const taskIndex = tasks.value.findIndex(t => t.id === id)
    if (taskIndex > -1) {
        const title = tasks.value[taskIndex]?.title || ''
        tasks.value.splice(taskIndex, 1)
        showAlert(`Task "${title}" deleted`, 'danger')
    }
}

const addTask = () => {
    const newId = Math.max(0, ...tasks.value.map(t => t.id)) + 1
    tasks.value.push({
        id: newId,
        title: `New Task ${newId}`,
        description: 'This is a newly created task.',
        status: 'pending',
        category: 'Development'
    })
    showAlert('New task created successfully')
}

onMounted(() => {
    fetchTasks()
})
</script>

<template>
    <div class="min-h-screen bg-gray-50 dark:bg-gray-900 pb-20">

        <!-- Top Navigation / Header Area -->
        <div
            class="bg-white dark:bg-gray-800 border-b border-gray-200 dark:border-gray-700 sticky top-0 z-50 glass-panel">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
                <div class="flex items-center gap-2">
                    <div
                        class="w-8 h-8 rounded-lg bg-gradient-to-br from-brand-500 to-brand-700 flex items-center justify-center text-white font-bold shadow-lg shadow-brand-500/30">
                        V
                    </div>
                    <span class="font-bold text-xl tracking-tight text-gray-900 dark:text-white">VifUI<span
                            class="text-brand-600">Dash</span></span>
                </div>

                <div class="flex items-center gap-4">
                    <Button variant="ghost" size="sm" class="text-gray-500">
                        Help
                    </Button>
                    <div
                        class="w-8 h-8 rounded-full bg-gray-200 dark:bg-gray-700 overflow-hidden border-2 border-white dark:border-gray-600 shadow-sm">
                        <img src="https://ui-avatars.com/api/?name=Felix&background=0d9488&color=fff" alt="User" />
                    </div>
                </div>
            </div>
        </div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 space-y-8">

            <!-- Breadcrumb & Page Header -->
            <div class="space-y-4">
                <BreadcrumbRoot>
                    <BreadcrumbList>
                        <BreadcrumbItem>
                            <BreadcrumbLink href="#" class="text-gray-500 hover:text-brand-600 transition-colors">Home
                            </BreadcrumbLink>
                        </BreadcrumbItem>
                        <BreadcrumbSeparator />
                        <BreadcrumbItem>
                            <BreadcrumbLink href="#" class="text-gray-500 hover:text-brand-600 transition-colors">
                                Projects</BreadcrumbLink>
                        </BreadcrumbItem>
                        <BreadcrumbSeparator />
                        <BreadcrumbItem>
                            <BreadcrumbLink href="#" class="font-medium text-brand-600">Dashboard</BreadcrumbLink>
                        </BreadcrumbItem>
                    </BreadcrumbList>
                </BreadcrumbRoot>

                <div class="flex flex-col md:flex-row md:items-center justify-between gap-4">
                    <div>
                        <h1 class="text-4xl font-extrabold text-gray-900 dark:text-white tracking-tight">Project
                            Dashboard</h1>
                        <p class="text-lg text-gray-500 mt-2 max-w-2xl">Manage your tasks, track progress, and
                            collaborate with your team effectively.</p>
                    </div>
                    <Button color="brand" size="lg" @click="addTask"
                        class="shadow-lg shadow-brand-500/30 hover:shadow-brand-500/40 transition-all active:scale-95">
                        <span class="mr-2 text-xl">+</span> Add New Task
                    </Button>
                </div>
            </div>

            <!-- Stats Overview -->
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <div
                    class="bg-white dark:bg-gray-800 rounded-xl p-6 border border-gray-100 dark:border-gray-700 shadow-sm hover:shadow-md transition-shadow relative overflow-hidden group">
                    <div
                        class="absolute top-0 right-0 w-32 h-32 bg-brand-50 dark:bg-brand-900/20 rounded-full -mr-10 -mt-10 transition-transform group-hover:scale-110">
                    </div>
                    <div class="relative z-10">
                        <p class="text-sm font-medium text-gray-500 uppercase tracking-wider">Total Tasks</p>
                        <p class="text-4xl font-bold text-gray-900 dark:text-white mt-2">{{ tasks.length }}</p>
                    </div>
                </div>
                <div
                    class="bg-white dark:bg-gray-800 rounded-xl p-6 border border-gray-100 dark:border-gray-700 shadow-sm hover:shadow-md transition-shadow relative overflow-hidden group">
                    <div
                        class="absolute top-0 right-0 w-32 h-32 bg-orange-50 dark:bg-orange-900/20 rounded-full -mr-10 -mt-10 transition-transform group-hover:scale-110">
                    </div>
                    <div class="relative z-10">
                        <p class="text-sm font-medium text-gray-500 uppercase tracking-wider">In Progress</p>
                        <p class="text-4xl font-bold text-orange-600 dark:text-orange-400 mt-2">{{ activeTasks.length }}
                        </p>
                    </div>
                </div>
                <div
                    class="bg-white dark:bg-gray-800 rounded-xl p-6 border border-gray-100 dark:border-gray-700 shadow-sm hover:shadow-md transition-shadow relative overflow-hidden group">
                    <div
                        class="absolute top-0 right-0 w-32 h-32 bg-green-50 dark:bg-green-900/20 rounded-full -mr-10 -mt-10 transition-transform group-hover:scale-110">
                    </div>
                    <div class="relative z-10">
                        <p class="text-sm font-medium text-gray-500 uppercase tracking-wider">Completed</p>
                        <p class="text-4xl font-bold text-green-600 dark:text-green-400 mt-2">{{ completedTasks.length
                        }}</p>
                    </div>
                </div>
            </div>

            <!-- Alert Notification -->
            <div class="h-16"> <!-- Fixed height placeholder to prevent layout shift -->
                <transition enter-active-class="transition duration-300 ease-out"
                    enter-from-class="transform -translate-y-2 opacity-0"
                    enter-to-class="transform translate-y-0 opacity-100"
                    leave-active-class="transition duration-200 ease-in"
                    leave-from-class="transform translate-y-0 opacity-100"
                    leave-to-class="transform -translate-y-2 opacity-0">
                    <AlertRoot v-if="alertVisible" :color="alertType" variant="soft"
                        class="mb-4 shadow-sm border border-current/10">
                        <AlertIcon :icon="alertType === 'success' ? 'lucide:check-circle' : 'lucide:alert-circle'"
                            class="w-5 h-5" />
                        <AlertContent>
                            <AlertHeader>
                                <AlertTitle class="font-semibold">
                                    {{ alertType === 'success' ? 'Success' : 'Action Completed' }}
                                </AlertTitle>
                                <AlertDescription>{{ alertMessage }}</AlertDescription>
                            </AlertHeader>
                        </AlertContent>
                        <AlertClose @click="alertVisible = false" />
                    </AlertRoot>
                </transition>
            </div>

            <!-- Loading State -->
            <div v-if="loading" class="flex flex-col items-center justify-center py-32">
                <Spinner size="xl" color="primary" class="text-brand-600" />
                <p class="mt-6 text-gray-500 font-medium animate-pulse">Loading dashboard data...</p>
            </div>

            <!-- Dashboard Content -->
            <div v-else class="grid grid-cols-1 lg:grid-cols-4 gap-8">

                <!-- Sidebar / Categories -->
                <div class="lg:col-span-1 space-y-6">
                    <div
                        class="bg-white dark:bg-gray-800 rounded-lg shadow-sm border border-gray-200 dark:border-gray-700 overflow-hidden">
                        <div
                            class="p-4 border-b border-gray-100 dark:border-gray-700 bg-gray-50/50 dark:bg-gray-800/50">
                            <h2 class="font-semibold text-gray-900 dark:text-white">Categories</h2>
                        </div>
                        <AccordionRoot type="single" collapsible class="divide-y divide-gray-100 dark:divide-gray-700">
                            <AccordionItem v-for="category in categories" :key="category" :value="category">
                                <AccordionHeader class="flex">
                                    <AccordionTrigger
                                        class="flex flex-1 items-center justify-between px-4 py-3 text-sm font-medium text-gray-700 dark:text-gray-300 hover:bg-gray-50 dark:hover:bg-gray-700/50 transition-colors [&[data-state=open]]:bg-brand-50 [&[data-state=open]]:text-brand-700 dark:[&[data-state=open]]:bg-brand-900/20 dark:[&[data-state=open]]:text-brand-300 [&[data-state=open]>span>svg]:rotate-180">
                                        {{ category }}
                                        <AccordionIndicator as="span"
                                            class="text-gray-400 transition-transform duration-200">
                                            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"
                                                stroke-linecap="round" stroke-linejoin="round" class="h-4 w-4">
                                                <polyline points="6 9 12 15 18 9"></polyline>
                                            </svg>
                                        </AccordionIndicator>
                                    </AccordionTrigger>
                                </AccordionHeader>
                                <AccordionContent
                                    class="px-4 py-3 text-sm text-gray-600 dark:text-gray-400 bg-gray-50/30 dark:bg-gray-800/30">
                                    Tasks related to {{ category }} work stream.
                                </AccordionContent>
                            </AccordionItem>
                        </AccordionRoot>
                    </div>
                </div>

                <!-- Main Content -->
                <div class="lg:col-span-3 space-y-8">

                    <!-- Active Tasks -->
                    <section>
                        <div class="flex items-center justify-between mb-6">
                            <h2 class="text-xl font-bold text-gray-900 dark:text-white flex items-center gap-2">
                                Active Tasks
                                <span class="px-2.5 py-0.5 rounded-full bg-brand-100 text-brand-700 text-xs font-bold">
                                    {{ activeTasks.length }}
                                </span>
                            </h2>
                        </div>

                        <div v-if="activeTasks.length > 0" class="grid grid-cols-1 md:grid-cols-2 gap-5">
                            <TaskCard v-for="task in activeTasks" :key="task.id" :task="task"
                                @update:status="handleStatusUpdate" @delete="handleDelete" />
                        </div>
                        <div v-else
                            class="text-center py-16 bg-white dark:bg-gray-800 rounded-xl border-2 border-dashed border-gray-200 dark:border-gray-700">
                            <div
                                class="w-16 h-16 bg-green-50 text-green-500 rounded-full flex items-center justify-center mx-auto mb-4">
                                <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" fill="none" viewBox="0 0 24 24"
                                    stroke="currentColor">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                                        d="M5 13l4 4L19 7" />
                                </svg>
                            </div>
                            <h3 class="text-lg font-medium text-gray-900 dark:text-white">All caught up!</h3>
                            <p class="text-gray-500 dark:text-gray-400 mt-1">No active tasks at the moment.</p>
                        </div>
                    </section>

                    <Divider class="my-8" />

                    <!-- Completed Tasks -->
                    <section>
                        <div class="flex items-center gap-2 mb-6">
                            <h2 class="text-xl font-bold text-gray-900 dark:text-white">Completed Tasks</h2>
                            <span class="px-2.5 py-0.5 rounded-full bg-green-100 text-green-700 text-xs font-bold">
                                {{ completedTasks.length }}
                            </span>
                        </div>

                        <div
                            class="grid grid-cols-1 md:grid-cols-2 gap-5 opacity-80 hover:opacity-100 transition-opacity">
                            <TaskCard v-for="task in completedTasks" :key="task.id" :task="task"
                                @update:status="handleStatusUpdate" @delete="handleDelete" />
                        </div>
                    </section>
                </div>

            </div>
        </div>
    </div>
</template>