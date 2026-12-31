<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="riis51qtn"/><path class="kqtdadczq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:steering-wheel-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.kqtdadczq {
  d: path("M2 12C2 6.477 6.477 2 12 2s10 4.477 10 10s-4.477 10-10 10S2 17.523 2 12m3.625-4.836L10.05 9.72a3 3 0 0 1 3.9 0l4.425-2.556A8 8 0 0 0 12.003 4a8.02 8.02 0 0 0-6.378 3.164m3.425 4.287L4.624 8.896A8 8 0 0 0 5.072 16A8 8 0 0 0 11 19.939v-5.11a3 3 0 0 1-1.95-3.378m10.326-2.555l-4.426 2.555A3 3 0 0 1 13 14.829v5.11a8.005 8.005 0 0 0 6.376-11.043");
}

.riis51qtn {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M2 12C2 6.477 6.477 2 12 2s10 4.477 10 10s-4.477 10-10 10S2 17.523 2 12");
}

</style>
