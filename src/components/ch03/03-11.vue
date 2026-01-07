<template>
    <ul>
        <li v-for="(fruit, index) in fruits" :key="index">{{ fruit.name }} - {{ fruit.price }}</li>
    </ul>
</template>

<script>
export default {
    data() {
        return {
            fruits: [
                { name: "사과", price: "1,000원" },
                { name: "딸기", price: "2,000원" },
                { name: "바나나", price: "3,000원" },
                { name: "수박", price: "4,000원" },
            ],
        };
    },
};
</script>

<style scoped></style>
