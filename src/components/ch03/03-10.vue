<template>
    <ul>
        <li v-for="item in items">{{ item.fruit }} - {{ item.price }}</li>
    </ul>
</template>

<script>
export default {
    data() {
        return {
            items: [
                { fruit: "사과", price: "1,000원" },
                { fruit: "딸기", price: "2,000원" },
                { fruit: "바나나", price: "3,000원" },
                { fruit: "수박", price: "4,000원" },
            ],
        };
    },
};
</script>

<style scoped></style>
