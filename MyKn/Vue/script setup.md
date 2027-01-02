
## scriptとの違い

### 使わない例

```vue
<script lang="ts">
import { defineComponent, ref } from 'vue'
export default defineComponent({
  props: {
    msg: {
      type: String,
      required: true,
    }
  },
  setup() {
    const count = ref(0)
    return {
      count,
    }
  }
})
</script>
```
### 使う例

```vue
<script setup lang="ts">
import { ref } from 'vue'

defineProps<{ msg: string }>()

const count = ref(0)
</script>
```