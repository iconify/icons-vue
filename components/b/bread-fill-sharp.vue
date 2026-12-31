<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dtuegtybb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:bread-fill-sharp" /></template>
<style>
.dtuegtybb {
  fill: currentColor;
  d: path("M13 4c1.606 0 3.06.964 3.686 2.443c.461 1.09.402 2.351-.112 3.412a4.2 4.2 0 0 1-1.193 1.483a1 1 0 0 0-.381.785V20H5a1 1 0 0 1-1-1v-7.394c-2.222-1.387-2.725-4.537-.828-6.434a4 4 0 0 1 1.271-.857A4 4 0 0 1 6 4Zm4.473 0H18c1.064 0 2.078.418 2.828 1.172c1.897 1.897 1.394 5.047-.828 6.434V19a1 1 0 0 1-1 1h-2v-7.416c2.444-2.257 2.699-6.102.473-8.584");
}

</style>
