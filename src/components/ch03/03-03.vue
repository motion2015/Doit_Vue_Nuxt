<template>
    <div>
        <h1>{{ message }}</h1>
        <h1 v-html="messageHTML"></h1>
    </div>
</template>

<script>
export default {
    data() {
        return {
            message: "오리지널 메시지 데이터",
            messageHTML: "<h2 style='color: blue'>HTML 코드 메시지</h2>",
        };
    },
};
</script>

<style scoped></style>
