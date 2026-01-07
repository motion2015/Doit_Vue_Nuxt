<script setup>
import { ref } from "vue";

/** 반응형 상태값 정의 */
const count = ref(0);

/** 메서드 정의 */
const increment = () => {
    count.value++;
};
</script>

<style scoped></style>
