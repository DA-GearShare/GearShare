<script setup lang="ts">
import { useReservationStore } from "@/stores/ReservationStore.ts";
import { ref } from "vue";

const reservationStore = useReservationStore();
const files = ref<File[]>([]);
const phase = ref('');

const props = defineProps<{
    title: string;
    reservation_id: string;
}>();

const emit = defineEmits<{
    close: [];
}>();

function onFiles(event: Event) {
    const input = event.target as HTMLInputElement;
    files.value = Array.from(input.files ?? []);
}

async function uploadPhotos(phase: string) {
    for (const file of files.value) {
        const res = await reservationStore.uploadConditionPhotos(props.reservation_id, file, phase);

        if (!res) {
            return;
        }
    }
    files.value = [];
}

</script>

<template>
    <div class="overlay" @click.self="emit('close')">
        <div class="card modal">
            <h3>{{ title }}</h3>
            <input type="file" accept="image/*" multiple @change="onFiles">
            <select v-model="phase">
                <option value="" disabled>Bitte wählen</option>
                <option value="pickup">Ausgabe</option>
                <option value="return">Rückgabe</option>
            </select>
            <button type="button" class="btn-primary" :disabled="!phase || files.length === 0" @click="uploadPhotos(phase)">Hochladen</button>
            <button type="button" class="btn-secondary" @click="emit('close')">Schließen</button>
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
</style>
