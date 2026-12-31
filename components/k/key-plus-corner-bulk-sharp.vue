<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="atb2icbyp"/><path class="b9w3t_81k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:key-plus-corner-bulk-sharp" /></template>
<style>
.atb2icbyp {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M9.957 9.793a4.535 4.535 0 1 1-6.415 6.414a4.535 4.535 0 1 1 6.415-6.414");
}

.b9w3t_81k {
  d: path("m14.793 3.543l1.25-1.25a.999.999 0 1 1 1.414 1.414l-.543.543l1.793 1.793a1 1 0 0 1-1.363 1.462a.999.999 0 0 1-1.462 1.363l-1.793-1.793l-4.132 4.132a.999.999 0 1 1-1.414-1.414ZM19 17h2a1 1 0 0 1 0 2h-2v2a1 1 0 0 1-2 0v-2h-2a1 1 0 0 1 0-2h2v-2a1 1 0 0 1 2 0Z");
}

.cuyn6tgcc {
  fill: currentColor;
}

</style>
