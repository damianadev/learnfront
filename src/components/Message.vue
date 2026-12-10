<script setup>
defineProps({
    type: {
        type: String,
        required: true,
        validator(value) {
            return ['success', 'danger', 'warning', 'info'].includes(value);
        }
    },
    title: {
        type: String,
        required: false
    }
});
</script>

<template>
    <article class="message" :class="`is-${type}`">
        <div v-if="title" class="message-header">
            <p>{{ title }}</p>
        </div>
        <div class="message-body">
            <slot />
        </div>
    </article>
</template>
