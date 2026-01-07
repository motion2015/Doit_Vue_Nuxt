<template>
    <input v-model="username" />
    <p>입력한 이름: {{ username }}</p>
</template>

<script>
export default {
    data() {
        return {
            username: "",
        };
    },
};
</script>

<style lang="scss" scoped></style>
