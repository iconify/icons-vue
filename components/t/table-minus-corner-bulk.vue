<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="rpa7ashzz"/><path class="s7p82rb6r"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:table-minus-corner-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.rpa7ashzz {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M15 14a3 3 0 0 0-2.604 1.499a1 1 0 0 1-.396.384V20a1 1 0 0 1-1 1H6a3 3 0 0 1-3-3V6a3 3 0 0 1 3-3h12a3 3 0 0 1 3 3v7a1 1 0 0 1-1 1Z");
}

.s7p82rb6r {
  d: path("M13 8h7a1 1 0 0 1 0 2H4a1 1 0 0 1 0-2h7V4a1 1 0 0 1 2 0Zm-1.874 6a1 1 0 0 1 0 2H4a1 1 0 0 1 0-2ZM21 16a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2Z");
}

</style>
