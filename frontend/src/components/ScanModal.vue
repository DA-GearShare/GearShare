<script setup lang="ts">
import { onMounted, onUnmounted, ref } from 'vue';
import { BrowserMultiFormatReader, type IScannerControls } from '@zxing/browser';

defineProps<{
    title: string;
}>();

const emit = defineEmits<{
    scanned: [code: string];
    close: [];
}>();

const code = ref('');
const input = ref<HTMLInputElement | null>(null);
const video = ref<HTMLVideoElement | null>(null);
const isTouch = window.matchMedia('(pointer: coarse)').matches;
const cameraError = ref('');

let controls: IScannerControls | null = null;

async function startCamera() {
    if (!video.value) {
        return;
    }

    try {
        const reader = new BrowserMultiFormatReader();

        controls = await reader.decodeFromConstraints(
            { video: { facingMode: 'environment' } },
            video.value,
            (result, error, scanner) => {
                if (result) {
                    scanner.stop();
                    emit('scanned', result.getText());
                }
            },
        );
    } catch (e) {
        const name = e instanceof Error ? e.name : '';

        if (name === 'NotAllowedError') {
            cameraError.value = 'Kamerazugriff verweigert. Bitte in den Browser-Einstellungen erlauben oder den Code eintippen.';
        } else if (name === 'NotFoundError') {
            cameraError.value = 'Keine Kamera gefunden. Bitte den Code eintippen.';
        } else {
            cameraError.value = 'Die Kamera konnte nicht gestartet werden. Bitte den Code eintippen.';
        }
    }
}

onUnmounted(() => {
    controls?.stop();
});

onMounted(() => {
    if (isTouch) {
        startCamera();
    } else {
        input.value?.focus();
    }
});

function sendCode() {
    if (code.value.trim() === '') {
        return;
    }

    emit('scanned', code.value.trim());
}
</script>

<template>
    <div class="overlay" @click.self="emit('close')">
        <div class="card modal">
            <h3>{{ title }}</h3>
            <p class="meta">Scanner bereit: Code jetzt scannen (oder eintippen).</p>

            <p v-if="cameraError" class="message-error">{{ cameraError }}</p>
            <video v-if="isTouch" ref="video" autoplay playsinline muted></video>

            <form class="manual" @submit.prevent="sendCode">
                <input ref="input" v-model="code" type="text" placeholder="Code" autocomplete="off">
                <button type="submit" class="btn-primary" :disabled="!code.trim()">Übernehmen</button>
            </form>

            <button type="button" class="btn-secondary" @click="emit('close')">Abbrechen</button>
        </div>
    </div>
</template>

<style scoped>
.overlay {
    position: fixed;
    inset: 0;
    z-index: 2000;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: var(--space-l);
    background: rgba(17, 24, 39, 0.5);
}

.modal {
    display: flex;
    flex-direction: column;
    gap: var(--space-m);
    width: 100%;
    max-width: 420px;
    padding: var(--space-l);
}

.modal h3,
.modal p {
    margin: 0;
}

.manual {
    display: flex;
    flex-direction: column;
    gap: var(--space-s);
}

video {
    width: 100%;
}
</style>
