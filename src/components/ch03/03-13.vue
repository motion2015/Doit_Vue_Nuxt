<template>
    <!-- v-on 디렉티브를 사용하여 클릭 이벤트 핸들러를 바인딩 -->
    <button v-on:click="handleClick">클릭하세요</button>
</template>

<script>
export default {
    data() {
        return {};
    },
    methods: {
        handleClick() {
            console.log("버튼이 클릭되었습니다.");
        },
    },
};
</script>

<style scoped></style>
