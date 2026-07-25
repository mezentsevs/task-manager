<template>
    <div class="markdown-viewer-wrapper">
        <textarea ref="viewerRef" class="w-full" />
    </div>
</template>

<script setup lang="ts">
import 'easymde/dist/easymde.min.css';
import { ref, onMounted, onUnmounted } from 'vue';
import Easymde from 'easymde';

const props = defineProps<{
    source: string;
}>();

const viewerRef = ref<HTMLTextAreaElement | null>(null);
let easymde: Easymde | null = null;

onMounted(() => {
    if (!viewerRef.value) return;
    easymde = new Easymde({
        element: viewerRef.value,
        initialValue: props.source,
        spellChecker: false,
        status: false,
        toolbar: false,
        autoDownloadFontAwesome: false,
        previewOnly: true,
    } as any);
    const cm = easymde.codemirror;
    cm.setOption('readOnly', true);
    cm.setOption('cursorBlinkRate', 0);
    cm.setOption('disableInput' as any, true);
    (easymde as any).togglePreview();
});

onUnmounted(() => {
    easymde?.toTextArea();
    easymde = null;
});
</script>

<style>
.markdown-viewer-wrapper .CodeMirror,
.markdown-viewer-wrapper .editor-preview {
    @apply bg-white dark:bg-gray-800 text-gray-900 dark:text-gray-100;
}

.markdown-viewer-wrapper .CodeMirror {
    @apply max-h-[33vh];
}

.markdown-viewer-wrapper .editor-toolbar {
    @apply hidden;
}
</style>
