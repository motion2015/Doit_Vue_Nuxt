<script>
import { ref } from "vue";

export default {
    setup() {
        /** 반응형 상태값 정의 */
        const count = ref(0);

        /** 메서드 정의 */
        const increment = () => {
            count.value++;
        };

        return { count, increment };
    },
};
</script>
