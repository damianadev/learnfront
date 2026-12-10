<script setup>
import axios from 'axios';
import { ref, onMounted } from 'vue';
import Message from '../components/Message.vue';

const APIurl = 'https://dog.ceo/api/breeds/image/random/12';

let dogs = ref([]);
let loading = ref(false);
let error = ref(null);

async function getDogs(url) {
    loading.value = true;
    error.value = null;

    try {
        let res = await axios.get(url);
        dogs.value = res.data.message;
    } catch (err) {
        error.value = 'Failed to load dogs!';
    } finally {
        loading.value = false;
    }
}

onMounted(() => {
    getDogs(APIurl);
});
</script>

<template>
    <section class="section">
        <div class="container">
            <h1 class="title">Dogs</h1>

            <Message v-if="loading" type="info" title="Loading">
                Loading dogs...
            </Message>

            <Message v-if="error" type="danger" title="Error">
                {{ error }}
            </Message>

            <div class="columns is-multiline">
                <div class="column is-3" v-for="dog in dogs" :key="dog">
                    <div class="card">
                        <div class="card-image">
                            <figure class="image is-4by3">
                                <img :src="dog" alt="Dog">
                            </figure>
                        </div>
                    </div>
                </div>
            </div>

            <button class="button is-primary" @click="getDogs(APIurl)" :class="{ 'is-loading': loading }" :disabled="loading">
                New Dogs
            </button>
        </div>
    </section>
</template>
