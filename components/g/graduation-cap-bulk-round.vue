<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="eo6knabat"/><path class="ug7h5kvya"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:graduation-cap-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.eo6knabat {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M20.447 10.894L17 12.618V16c0 .53-.211 1.023-.551 1.424c-1.78 2.103-7.118 2.103-8.898 0C7.211 17.023 7 16.53 7 16v-3.382l-3.447-1.724a.998.998 0 0 1 0-1.788l7.105-3.553a3 3 0 0 1 2.684 0l7.105 3.553a.998.998 0 0 1 0 1.788");
}

.ug7h5kvya {
  d: path("M21 15a1 1 0 0 1-2 0v-5a1 1 0 0 1 2 0ZM8.447 11.106l3.106 1.552a1 1 0 0 0 .894 0l3.106-1.552a1 1 0 0 1 1.445.954a1 1 0 0 1-.551.834l-3.105 1.553a3 3 0 0 1-2.684 0l-3.105-1.553a1 1 0 1 1 .894-1.788");
}

</style>
