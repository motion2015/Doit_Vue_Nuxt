<template>
    <h1 v-if="score > 90">Excellent!!</h1>
    <h1 v-else-if="score > 75">Good!</h1>
    <h1 v-else>Needs Improvement.</h1>
</template>

<script>
export default {
    data() {
        return {
            score: 80,
        };
    },
};
</script>

<style scoped></style>
