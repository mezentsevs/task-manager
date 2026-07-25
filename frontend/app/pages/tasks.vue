<template>
    <div class="mx-auto max-w-4xl w-full self-start px-4 pt-20 pb-8 sm:px-6 lg:px-8">
        <div class="mb-6 flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between">
            <div class="flex items-center gap-4">
                <button
                    class="inline-flex items-center gap-1 text-sm text-gray-600 hover:text-gray-900 dark:text-gray-400 dark:hover:text-gray-200"
                    @click="router.push('/')">
                    <ArrowLeftIcon class="h-4 w-4" />
                    Back
                </button>
                <Heading :level="1" class="text-3xl">Tasks</Heading>
            </div>
            <PrimaryButton class="w-full sm:w-40" @click="openCreateModal">Add Task</PrimaryButton>
        </div>

        <div class="mb-4 flex flex-col gap-4 sm:flex-row">
            <Input
                id="search"
                v-model="searchQuery"
                name="search"
                placeholder="Search tasks..."
                class="w-full sm:flex-1"
                @input="debouncedSearch" />
            <select
                id="status"
                v-model="statusFilter"
                name="status"
                class="w-full sm:w-40 px-3 py-2 pr-8 border-gray-300 dark:border-gray-700 dark:bg-gray-800 dark:text-gray-300 rounded-md shadow-sm">
                <option value="">All statuses</option>
                <option value="pending">Pending</option>
                <option value="in_progress">In Progress</option>
                <option value="completed">Completed</option>
            </select>
        </div>

        <div v-if="loading" class="py-4 text-center text-gray-600 dark:text-gray-400">
            Loading...
        </div>
        <div v-else-if="error" class="py-4 text-center text-red-500">
            {{ error }}
        </div>
        <div v-else-if="!tasks.length" class="py-4 text-center text-gray-600 dark:text-gray-400">
            No tasks found.
        </div>
        <div v-else class="overflow-x-auto rounded-lg bg-white shadow dark:bg-gray-800">
            <table class="w-full">
                <thead class="bg-gray-50 dark:bg-gray-700">
                    <tr>
                        <th
                            class="px-6 py-3 text-left text-xs font-medium uppercase tracking-wider text-gray-500 dark:text-gray-300">
                            Title
                        </th>
                        <th
                            class="px-6 py-3 text-left text-xs font-medium uppercase tracking-wider text-gray-500 dark:text-gray-300 cursor-pointer select-none"
                            @click="toggleSort(SortField.Status)">
                            <div class="flex items-center gap-1">
                                Status
                                <SortAscIcon
                                    v-if="
                                        sortBy === SortField.Status && sortOrder === SortOrder.Asc
                                    "
                                    class="h-4 w-4" />
                                <SortDescIcon
                                    v-if="
                                        sortBy === SortField.Status && sortOrder === SortOrder.Desc
                                    "
                                    class="h-4 w-4" />
                            </div>
                        </th>
                        <th
                            class="px-6 py-3 text-left text-xs font-medium uppercase tracking-wider text-gray-500 dark:text-gray-300 cursor-pointer select-none"
                            @click="toggleSort(SortField.DueDate)">
                            <div class="flex items-center gap-1">
                                Due Date
                                <SortAscIcon
                                    v-if="
                                        sortBy === SortField.DueDate && sortOrder === SortOrder.Asc
                                    "
                                    class="h-4 w-4" />
                                <SortDescIcon
                                    v-if="
                                        sortBy === SortField.DueDate && sortOrder === SortOrder.Desc
                                    "
                                    class="h-4 w-4" />
                            </div>
                        </th>
                        <th
                            class="px-6 py-3 text-left text-xs font-medium uppercase tracking-wider text-gray-500 dark:text-gray-300">
                            Actions
                        </th>
                    </tr>
                </thead>
                <tbody class="divide-y divide-gray-200 dark:divide-gray-700">
                    <tr
                        v-for="task in tasks"
                        :key="task.id"
                        class="hover:bg-gray-50 dark:hover:bg-gray-700">
                        <td
                            class="max-w-xs px-6 py-4 text-sm text-gray-900 dark:text-gray-100 truncate">
                            {{ task.title }}
                        </td>
                        <td class="px-6 py-4 text-sm">
                            <TaskStatus :status="task.status" />
                        </td>
                        <td class="px-6 py-4 text-sm text-gray-500 dark:text-gray-400">
                            {{ toDateInputFormat(task.due_date) || '-' }}
                        </td>
                        <td class="px-6 py-4 text-sm">
                            <div class="flex gap-2">
                                <button
                                    class="text-green-500 hover:text-green-700 dark:text-green-400 dark:hover:text-green-300"
                                    @click="openViewModal(task)">
                                    View
                                </button>
                                <button
                                    v-if="canEdit(task)"
                                    class="text-blue-500 hover:text-blue-700 dark:text-blue-400 dark:hover:text-blue-300"
                                    @click="openEditModal(task)">
                                    Edit
                                </button>
                                <button
                                    v-if="canDelete(task)"
                                    class="text-red-500 hover:text-red-700 dark:text-red-400 dark:hover:text-red-300"
                                    @click="handleDelete(task.id)">
                                    Delete
                                </button>
                            </div>
                        </td>
                    </tr>
                </tbody>
            </table>
        </div>

        <div v-if="meta.last_page > 1" class="mt-4 flex justify-center">
            <nav class="inline-flex gap-2">
                <button
                    v-for="page in meta.last_page"
                    :key="page"
                    :disabled="page === meta.current_page"
                    class="rounded px-3 py-1 text-sm border-gray-300 dark:border-gray-600 dark:text-gray-300"
                    :class="{
                        'bg-blue-500 text-white': page === meta.current_page,
                        'border dark:bg-gray-800': page !== meta.current_page,
                    }"
                    @click="goToPage(page)">
                    {{ page }}
                </button>
            </nav>
        </div>

        <TaskModal
            v-if="showModal"
            :task="selectedTask"
            :is-viewing="isViewing"
            :server-error="serverError"
            @close="closeModal"
            @save="handleSave" />
    </div>
</template>

<script setup lang="ts">
import { ref, watch, onMounted } from 'vue';
import { SortField, SortOrder } from '~/enums/SortEnums';
import { storeToRefs } from 'pinia';
import { toDateInputFormat } from '~/helpers/DateHelper';
import { useAuthStore } from '~/stores/auth';
import { useDebounce } from '~/composables/useDebounce';
import { useRoute, useRouter } from 'vue-router';
import { useTaskStore } from '~/stores/tasks';
import ArrowLeftIcon from '~/components/icons/ArrowLeftIcon.vue';
import Heading from '~/components/uikit/headings/Heading.vue';
import Input from '~/components/uikit/inputs/Input.vue';
import PrimaryButton from '~/components/uikit/buttons/PrimaryButton.vue';
import SortAscIcon from '~/components/icons/SortAscIcon.vue';
import SortDescIcon from '~/components/icons/SortDescIcon.vue';
import TaskModal from '~/components/tasks/TaskModal.vue';
import TaskStatus from '~/components/tasks/TaskStatus.vue';

import type { Task, TaskFilters } from '~/types/TaskTypes';

const route = useRoute();
const router = useRouter();

const authStore = useAuthStore();
const taskStore = useTaskStore();

const { tasks, meta, loading, error } = storeToRefs(taskStore);

const isViewing = ref<boolean>(false);
const searchQuery = ref<string>((route.query.search as string) || '');
const selectedTask = ref<Task | null>(null);
const serverError = ref<string>('');
const showModal = ref<boolean>(false);
const sortBy = ref<SortField>(SortField.CreatedAt);
const sortOrder = ref<SortOrder>(SortOrder.Desc);
const statusFilter = ref<TaskFilters['status']>(
    (route.query.status as TaskFilters['status']) || '',
);

const fetchTasks = async (page?: number): Promise<void> => {
    const filters: TaskFilters = {
        search: searchQuery.value || undefined,
        status: statusFilter.value || undefined,
        sort_by: sortBy.value,
        order: sortOrder.value,
        page,
    };
    await taskStore.fetchTasks(filters);
};

const debouncedSearch = useDebounce(() => {
    fetchTasks();
}, 300);

const syncUrl = (): void => {
    const query: Record<string, string> = {};
    if (searchQuery.value) query.search = searchQuery.value;
    if (statusFilter.value) query.status = statusFilter.value;
    router.replace({ query });
};

watch(searchQuery, () => {
    syncUrl();
});

watch(statusFilter, () => {
    syncUrl();
    fetchTasks();
});

const toggleSort = (field: SortField): void => {
    if (sortBy.value === field) {
        sortOrder.value = sortOrder.value === SortOrder.Asc ? SortOrder.Desc : SortOrder.Asc;
    } else {
        sortBy.value = field;
        sortOrder.value = SortOrder.Asc;
    }
    fetchTasks();
};

const openCreateModal = (): void => {
    selectedTask.value = null;
    showModal.value = true;
    isViewing.value = false;
    serverError.value = '';
};

const openEditModal = (task: Task): void => {
    selectedTask.value = { ...task };
    showModal.value = true;
    isViewing.value = false;
    serverError.value = '';
};

const openViewModal = (task: Task): void => {
    selectedTask.value = { ...task };
    showModal.value = true;
    isViewing.value = true;
    serverError.value = '';
};

const closeModal = (): void => {
    selectedTask.value = null;
    showModal.value = false;
    isViewing.value = false;
    serverError.value = '';
};

const handleSave = async (taskData: {
    title: string;
    description?: string;
    due_date?: string;
    status: string;
}): Promise<void> => {
    try {
        if (selectedTask.value) {
            await taskStore.updateTask(selectedTask.value.id, taskData);
        } else {
            await taskStore.createTask(taskData);
        }
        closeModal();
        await fetchTasks();
    } catch (err) {
        if (err instanceof Error) {
            serverError.value = err.message;
        }
    }
};

const handleDelete = async (taskId: number): Promise<void> => {
    if (!confirm('Are you sure?')) {
        return;
    }
    try {
        await taskStore.deleteTask(taskId);
        await fetchTasks();
    } catch (err) {
        if (err instanceof Error) {
            alert(err.message);
        }
    }
};

const goToPage = (page: number): void => {
    fetchTasks(page);
};

const canEdit = (task: Task): boolean => {
    return (
        authStore.user?.id === task.user_id || (authStore.user?.roles?.includes('admin') ?? false)
    );
};

const canDelete = (task: Task): boolean => {
    return (
        authStore.user?.id === task.user_id || (authStore.user?.roles?.includes('admin') ?? false)
    );
};

onMounted(() => {
    fetchTasks();
});
</script>
