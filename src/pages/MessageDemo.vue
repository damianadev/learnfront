<script setup>
import Message from '../components/Message.vue';
</script>

<template>
    <section class="section">
        <div class="container">
            <h1 class="title">Message Demo</h1>
            <p class="subtitle">Reusable Message Component</p>

            <Message type="success" title="Success">
                Operation completed successfully!
            </Message>

            <Message type="danger" title="Error">
                Something went wrong!
            </Message>

            <Message type="warning" title="Warning">
                Please check your input!
            </Message>

            <Message type="info" title="Information">
                Welcome to the application!
            </Message>
        </div>
    </section>
</template>
