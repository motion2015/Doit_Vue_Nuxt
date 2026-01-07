<template>
    <h1>{{ fullName }}</h1>

    <button @click="remainName">버튼 01</button>
    <button @click="changeName">버튼 02</button>
</template>

<script>
export default {
    data() {
        return {
            firstName: "홍",
            lastName: "길동",
        };
    },
    computed: {
        fullName() {
            console.log("Computed 호출!");
            return `${this.firstName} ${this.lastName}`;
        },
    },
    methods: {
        remainName() {
            this.firstName = "홍";
        },
        changeName() {
            this.firstName = "김";
        },
    },
};
</script>

<style scoped></style>
