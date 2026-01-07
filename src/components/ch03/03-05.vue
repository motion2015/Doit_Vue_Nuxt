<template>
    <!-- 인라인 스타일 -->
    <h3 style="color: red; font-size: 24px">인라인 스타일</h3>

    <!-- 스타일 바인딩 -->
    <h3 :style="{ color: fontColor, fontSize: fontSize + 'px' }">스타일 바인딩</h3>
</template>

<script>
export default {
    data() {
        return {
            className: "title",
            isActive: true,
        };
    },
};
</script>

<style scoped>
/** 스타일 영역 */
h1.active {
    color: green;
}
.title {
    color: orange;
}
</style>
