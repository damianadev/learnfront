<script setup>
defineProps({
    dog: {
        type: String,
        required: true
    }
});
</script>

<template>
    <div class="card">
        <div class="card-image">
            <figure class="image is-4by3">
                <img :src="dog" alt="Dog">
            </figure>
        </div>
    </div>
</template>