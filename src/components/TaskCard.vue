<script setup lang="ts">
import { Badge, Button, CardRoot as Card } from '@vifui/core'
import { computed } from 'vue'

export interface Task {
    id: number
    title: string
    description: string
    status: 'pending' | 'in-progress' | 'completed'
    category: string
}

interface Props {
    task: Task
}

interface Emits {
    (e: 'update:status', id: number, status: Task['status']): void
    (e: 'delete', id: number): void
}

const props = defineProps<Props>()
const emit = defineEmits<Emits>()

const statusConfig = computed(() => {
    switch (props.task.status) {
        case 'completed':
            return { color: 'success' as const, label: 'Completed', icon: 'CheckCircle', borderClass: 'border-l-green-500' }
        case 'in-progress':
            return { color: 'warning' as const, label: 'In Progress', icon: 'Clock', borderClass: 'border-l-orange-500' }
        case 'pending':
        default:
            return { color: 'neutral' as const, label: 'Pending', icon: 'Circle', borderClass: 'border-l-gray-300' }
    }
})

const handleStatusChange = () => {
    const statusFlow: Record<Task['status'], Task['status']> = {
        'pending': 'in-progress',
        'in-progress': 'completed',
        'completed': 'pending'
    }
    emit('update:status', props.task.id, statusFlow[props.task.status])
}

const handleDelete = () => {
    emit('delete', props.task.id)
}
</script>

<template>
    <Card
        class="bg-white dark:bg-gray-800 border border-gray-100 dark:border-gray-700 rounded-lg shadow-sm hover:shadow-lg hover:-translate-y-1 transition-all duration-300 p-5 border-l-4"
        :class="statusConfig.borderClass">
        <div class="flex flex-col h-full">
            <!-- Header -->
            <div class="flex items-start justify-between gap-3 mb-3">
                <Badge :color="statusConfig.color" variant="soft" size="sm" class="font-medium px-2.5">
                    {{ statusConfig.label }}
                </Badge>

                <Badge color="brand" variant="outline" size="sm" class="text-xs opacity-75">
                    {{ task.category }}
                </Badge>
            </div>

            <!-- Content -->
            <div class="flex-1 mb-6">
                <h3
                    class="text-lg font-bold text-gray-900 dark:text-white leading-tight mb-2 group-hover:text-brand-600 transition-colors">
                    {{ task.title }}
                </h3>
                <p class="text-sm text-gray-500 dark:text-gray-400 leading-relaxed line-clamp-2">
                    {{ task.description }}
                </p>
            </div>

            <!-- Actions -->
            <div class="flex items-center gap-3 pt-4 border-t border-gray-50 dark:border-gray-700/50 mt-auto">
                <Button size="sm" variant="ghost" color="brand"
                    class="flex-1 text-xs font-medium hover:bg-brand-50 hover:text-brand-700 dark:hover:bg-brand-900/20 py-2.5"
                    @click="handleStatusChange">
                    {{ task.status === 'completed' ? 'Reopen' : 'Advance' }}
                </Button>
                <div class="w-px h-4 bg-gray-200 dark:bg-gray-700"></div>
                <Button size="sm" variant="ghost" color="danger"
                    class="text-xs font-medium text-gray-400 hover:text-red-600 hover:bg-red-50 dark:hover:bg-red-900/20 px-3 py-2.5"
                    @click="handleDelete">
                    Delete
                </Button>
            </div>
        </div>
    </Card>
</template>
