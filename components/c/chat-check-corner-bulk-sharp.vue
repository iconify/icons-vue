<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="gg2ihgbll"/><path class="ick6313bi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chat-check-corner-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.gg2ihgbll {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m20.559 13.028l-.007.001a3 3 0 0 0-1.677.846l-1.293 1.293a1 1 0 0 1-1.175.177a3 3 0 0 0-1.299-.348a2.96 2.96 0 0 0-1.321.254a2.96 2.96 0 0 0-1.078.805a2.96 2.96 0 0 0-.619 1.194a1 1 0 0 1-.968.75H7.414l-3.707 3.707A1 1 0 0 1 2 21V3a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1v9a1 1 0 0 1-1 1q-.222-.002-.441.028");
}

.ick6313bi {
  d: path("m17 18.586l3.293-3.293a.999.999 0 1 1 1.414 1.414l-4 4a1 1 0 0 1-1.414 0l-2-2a1 1 0 0 1 1.414-1.414Z");
}

</style>
