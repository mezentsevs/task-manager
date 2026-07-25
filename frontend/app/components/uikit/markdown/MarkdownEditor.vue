<template>
    <div class="markdown-editor-wrapper rounded-md">
        <textarea ref="editorRef" class="w-full" />
    </div>
</template>

<script setup lang="ts">
import 'easymde/dist/easymde.min.css';
import { ref, onMounted, onUnmounted, watch } from 'vue';
import Easymde from 'easymde';

const model = defineModel<string>({ default: '' });
const editorRef = ref<HTMLTextAreaElement | null>(null);
let easymde: Easymde | null = null;

const isDark = (): boolean => document.documentElement.classList.contains('dark');

onMounted(() => {
    if (!editorRef.value) return;
    easymde = new Easymde({
        element: editorRef.value,
        initialValue: model.value,
        spellChecker: false,
        status: false,
        theme: isDark() ? 'dark' : 'light',
    });

    easymde.codemirror.on('change', () => {
        model.value = easymde?.value() ?? '';
    });
});

onUnmounted(() => {
    easymde?.toTextArea();
    easymde = null;
});

watch(model, newValue => {
    if (easymde && easymde.value() !== newValue) {
        easymde.value(newValue);
    }
});
</script>

<style>
.markdown-editor-wrapper .CodeMirror {
    @apply h-[33vh];
}

.markdown-editor-wrapper .CodeMirror-lines {
    @apply pb-4;
}

.markdown-editor-wrapper .editor-preview {
    @apply bg-white text-gray-900;
}

.dark .markdown-editor-wrapper .editor-toolbar {
    @apply bg-gray-700 border-gray-600;
}

.dark .markdown-editor-wrapper .editor-toolbar button {
    @apply text-gray-300;
}

.dark .markdown-editor-wrapper .editor-toolbar button:hover,
.dark .markdown-editor-wrapper .editor-toolbar button.active {
    @apply bg-gray-600 border-gray-500;
}

.dark .markdown-editor-wrapper .CodeMirror {
    @apply bg-gray-800 text-gray-200 border-gray-600;
}

.dark .markdown-editor-wrapper .CodeMirror-cursor {
    @apply !border-l-gray-200;
}

.dark .markdown-editor-wrapper .CodeMirror-selected {
    @apply bg-blue-500/30;
}

.dark .markdown-editor-wrapper .editor-preview {
    @apply bg-gray-800 text-gray-100;
}
</style>
