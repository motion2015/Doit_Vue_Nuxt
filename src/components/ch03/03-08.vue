<template>
    <h1 v-if="isVisible">v-if: {{ isVisible }}</h1>
    <h1 v-show="isVisible">v-show: {{ isVisible }}</h1>
    <h1 v-show="!isVisible">v-show: {{ isVisible }}</h1>
    <button @click="toggleVisibility">버튼</button>
</template>

<script>
export default {
    data() {
        return {
            isVisible: true,
        };
    },
    methods: {
        toggleVisibility() {
            this.isVisible = !this.isVisible;
        },
    },
};
</script>

<style scoped></style>
