<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="saoowdbol"/><path class="v_eoxhbcc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:restroom-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.saoowdbol {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M4 5a3 3 0 1 1 6 0a3 3 0 0 1-6 0m10 0a3 3 0 1 1 6 0a3 3 0 0 1-6 0m-3 4a1 1 0 0 1 1 1v3a1 1 0 0 1-1 1h-1v7a1 1 0 0 1-1 1H5a1 1 0 0 1-1-1v-7H3a1 1 0 0 1-1-1v-3a1 1 0 0 1 1-1Zm7 0a1 1 0 0 1 .936.649l3 8A1 1 0 0 1 21 19h-1v2a1 1 0 0 1-1 1h-4a1 1 0 0 1-1-1v-2h-1a1 1 0 0 1-.936-1.351l3-8A1 1 0 0 1 16 9Z");
}

.v_eoxhbcc {
  d: path("M4 5a3 3 0 1 1 6 0a3 3 0 0 1-6 0m10 0a3 3 0 1 1 6 0a3 3 0 0 1-6 0");
}

</style>
